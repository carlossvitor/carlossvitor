"""A shared, image-rendered terminal for a GitHub profile README."""

import fcntl
import io
import json
import os
import signal
import struct
import subprocess
import sys
import termios
import threading
import time
from collections import deque
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import unquote, urlsplit, parse_qs

import pyte
from PIL import Image, ImageDraw, ImageFont


HOST = "127.0.0.1"
PORT = int(os.environ.get("PORT", "8080"))
COLS, ROWS = 80, 24
FONT_PATH = os.environ.get("FONT_PATH", "/usr/share/fonts/truetype/dejavu/DejaVuSansMono.ttf")
FONT = ImageFont.truetype(FONT_PATH, 16)
SMALL_FONT = ImageFont.truetype(FONT_PATH, 14)
CELL_W, CELL_H = 10, 21
WIDTH, HEIGHT = COLS * CELL_W + 24, ROWS * CELL_H + 34
KEYS = {c: c.encode() for c in "abcdefghijklmnopqrstuvwxyz0123456789"}
KEYS.update({
    "space": b" ", "enter": b"\r", "backspace": b"\x7f", "tab": b"\t",
    "esc": b"\x1b", "up": b"\x1b[A", "down": b"\x1b[B",
    "right": b"\x1b[C", "left": b"\x1b[D", "ctrl-c": b"\x03",
    "ctrl-d": b"\x04", "ctrl-l": b"\x0c", "minus": b"-",
    "equals": b"=", "dot": b".", "slash": b"/", "comma": b",",
    "semicolon": b";", "apostrophe": b"'", "lbracket": b"[",
    "rbracket": b"]", "backslash": b"\\", "grave": b"`",
    "shift-1": b"!", "shift-2": b"@", "shift-3": b"#", "shift-4": b"$",
    "shift-5": b"%", "shift-6": b"^", "shift-7": b"&", "shift-8": b"*",
    "shift-9": b"(", "shift-0": b")", "shift-minus": b"_",
    "shift-equals": b"+", "shift-dot": b">", "shift-comma": b"<",
    "shift-slash": b"?", "shift-semicolon": b":", "shift-apostrophe": b'"',
    "shift-lbracket": b"{", "shift-rbracket": b"}",
    "shift-backslash": b"|", "shift-grave": b"~",
})
KEYS.update({f"shift-{c}": c.upper().encode() for c in "abcdefghijklmnopqrstuvwxyz"})
NAMED_COLORS = {
    "black": 0, "red": 1, "green": 2, "brown": 3, "yellow": 3, "blue": 4,
    "magenta": 5, "cyan": 6, "white": 7, "brightblack": 8, "brightred": 9,
    "brightgreen": 10, "brightbrown": 11, "brightyellow": 11, "brightblue": 12,
    "brightmagenta": 13, "brightcyan": 14, "brightwhite": 15,
}


def color_index(value, foreground):
    if value == "default":
        return -1 if foreground else -2
    if value in NAMED_COLORS:
        return NAMED_COLORS[value]
    if isinstance(value, str) and len(value) == 6:
        try:
            return 0x1000000 | int(value, 16)
        except ValueError:
            pass
    return -1 if foreground else -2


COMMANDS = {
    "clear": b"clear\r", "fastfetch": b"fastfetch\r", "htop": b"htop\r",
    "sl": b"sl\r", "cmatrix": b"cmatrix\r", "cbonsai -li": b"cbonsai -li\r",
    "nyancat": b"nyancat\r", "figlet hi": b"figlet hi\r",
    "fortune": b"fortune\r",
}


class Terminal:
    def __init__(self):
        self.lock = threading.RLock()
        self.changed = threading.Condition(self.lock)
        self.revision = 0
        self.screen = pyte.Screen(COLS, ROWS)
        self.stream = pyte.Stream(self.screen)
        self.master, slave = os.openpty()
        fcntl.ioctl(slave, termios.TIOCSWINSZ, struct.pack("HHHH", ROWS, COLS, 0, 0))

        def child_setup():
            os.setsid()
            fcntl.ioctl(slave, termios.TIOCSCTTY, 0)

        env = {"TERM": "xterm", "HOME": os.environ.get("HOME", "/tmp"),
               "PATH": "/usr/local/bin:/usr/bin:/bin:/usr/games", "LANG": "C.UTF-8",
               "PYTHONUNBUFFERED": "1"}
        self.child = subprocess.Popen(
            [sys.executable, "-u", os.path.join(os.path.dirname(__file__), "restricted_shell.py")],
            stdin=slave, stdout=slave,
            stderr=slave, preexec_fn=child_setup, env=env, cwd=env["HOME"]
        )
        os.close(slave)
        threading.Thread(target=self._read, daemon=True).start()

    def _read(self):
        while True:
            try:
                data = os.read(self.master, 4096)
            except OSError:
                break
            if not data:
                break
            with self.lock:
                self.stream.feed(data.decode("utf-8", "replace"))
                self.revision += 1
                self.changed.notify_all()

    def send(self, token):
        value = KEYS.get(token) or COMMANDS.get(token)
        if value is None:
            return False
        if token in COMMANDS:
            with self.lock:
                os.write(self.master, b"\x03")
            time.sleep(0.15)
        with self.lock:
            os.write(self.master, value)
        return True

    def snapshot(self):
        with self.lock:
            return list(self.screen.display), self.screen.cursor.x, self.screen.cursor.y

    def wait_for_change(self, revision, timeout):
        with self.changed:
            return self.changed.wait_for(lambda: self.revision != revision, timeout)

    def frame(self):
        with self.lock:
            lines = []
            for y in range(ROWS):
                row = self.screen.buffer[y]
                cells = []
                for x in range(COLS):
                    char = row[x]
                    fg = color_index(char.fg, True)
                    bg = color_index(char.bg, False)
                    u = 1 if char.underscore else 0
                    if cells and cells[-1][1] == fg and cells[-1][2] == bg and cells[-1][3] == u:
                        cells[-1][0] += char.data
                    else:
                        cells.append([char.data, fg, bg, u])
                while (cells and cells[-1][0].strip() == ""
                       and cells[-1][1] == -1 and cells[-1][2] == -2 and not cells[-1][3]):
                    cells.pop()
                lines.append(cells)
            cursor = self.screen.cursor
            return self.revision, {
                "lines": lines,
                "cursor": [cursor.x, cursor.y, 0 if cursor.hidden else 1],
                "left": "a shared terminal",
                "right": "carlos@terminal",
            }


terminal = None
recent = deque()
rate_lock = threading.Lock()


def allowed():
    """A shared limit also works when the public proxy hides client IPs."""
    with rate_lock:
        now = time.monotonic()
        while recent and now - recent[0] > 1:
            recent.popleft()
        if len(recent) >= 25:
            return False
        recent.append(now)
        return True


def render_screen(theme):
    dark = theme != "light"
    bg, fg, muted, cursor = (("#10141c", "#dce6f2", "#758397", "#7dd3fc") if dark
                              else ("#f7f9fc", "#17212f", "#657386", "#0369a1"))
    image = Image.new("RGB", (WIDTH, HEIGHT), bg)
    draw = ImageDraw.Draw(image)
    draw.text((12, 6), "●  ●  ●     carlos@terminal: ~", font=SMALL_FONT, fill=muted)
    lines, x, y = terminal.snapshot()
    for row, line in enumerate(lines):
        draw.text((12, 32 + row * CELL_H), line, font=FONT, fill=fg)
    if 0 <= x < COLS and 0 <= y < ROWS:
        draw.rectangle((12 + x * CELL_W, 34 + y * CELL_H,
                        20 + x * CELL_W, 51 + y * CELL_H), outline=cursor, width=1)
    output = io.BytesIO()
    image.save(output, format="PNG", optimize=True)
    return output.getvalue()


def render_key(token, theme):
    dark = theme != "light"
    bg, fg, edge = (("#202938", "#eef5ff", "#495a70") if dark
                    else ("#e8edf4", "#1f2937", "#aab6c6"))
    label = {"space": "space", "enter": "↵", "backspace": "⌫", "esc": "esc",
             "up": "↑", "down": "↓", "left": "←", "right": "→",
             "ctrl-c": "^C", "ctrl-d": "^D", "ctrl-l": "^L"}.get(token, token)
    width = max(38, len(label) * 11 + 18)
    if token == "space":
        width = 250
    image = Image.new("RGB", (width, 34), bg)
    draw = ImageDraw.Draw(image)
    draw.rounded_rectangle((1, 1, width - 2, 32), radius=5, outline=edge, width=2)
    box = draw.textbbox((0, 0), label, font=SMALL_FONT)
    draw.text(((width - (box[2] - box[0])) / 2, 7), label, fill=fg, font=SMALL_FONT)
    output = io.BytesIO()
    image.save(output, format="PNG")
    return output.getvalue()


SITE_HTML = '<!doctype html>\n<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">\n<title>terminal.wonka.codes</title>\n<style>\n@font-face{font-family:Mona;src:url(\'/font.otf\') format(\'opentype\');font-display:swap}\n:root{--page:#ffffff;--ink:#1f2328;--muted:#59636e;--rule:#d1d9e0}\n:root[data-theme=dark]{--page:#0d1117;--ink:#e6edf3;--muted:#9198a1;--rule:#3d444d}\nhtml{background:var(--page);color:var(--ink)}\nbody{margin:0;padding:56px 16px;display:flex;justify-content:center}\nmain{width:min(100%,600px);container-type:inline-size}\npre{margin:0;font:calc(100cqw / 48)/1.36 Mona,ui-monospace,monospace;white-space:pre;overflow:hidden}\npre .cur{background:var(--ink);color:var(--page)}\n.facts{display:flex;justify-content:space-between;margin:calc(100cqw / 40) 0 calc(100cqw / 18);font:calc(100cqw / 64) Mona,ui-monospace,monospace;letter-spacing:.14em;text-transform:uppercase;color:var(--muted);white-space:pre}\n.keys{font:calc(100cqw / 48) Mona,ui-monospace,monospace;line-height:2.1}\n.keys button{all:unset;cursor:pointer;margin-right:.62em;border-bottom:1px solid var(--rule);line-height:1.2}\n.keys button:hover{border-color:var(--ink)}\n.board{font:calc(100cqw / 48) Mona,ui-monospace,monospace;margin-bottom:calc(100cqw / 30)}\n.board .row{display:flex;height:calc(100cqw / 20)}\n.board button,.board .row>span{all:unset;flex:none;box-sizing:border-box;cursor:pointer;position:relative;display:flex;flex-direction:column;align-items:center;justify-content:center;line-height:1.15}\n.board .s{color:var(--muted)}\n.board button::after{content:"";position:absolute;left:4%;right:4%;bottom:4px;border-bottom:1px solid var(--rule)}\n.board button:hover::after{border-color:var(--ink)}\n#theme{all:unset;cursor:pointer;position:fixed;top:16px;right:16px;font:11px Mona,ui-monospace,monospace;letter-spacing:.14em;text-transform:uppercase;color:var(--muted)}\nimg.fallback{width:100%;display:block}\n</style>\n<script>\nlet theme;try{theme=localStorage.getItem(\'theme\')}catch(e){}\nif(theme!==\'light\'&&theme!==\'dark\')theme=matchMedia(\'(prefers-color-scheme: dark)\').matches?\'dark\':\'light\';\ndocument.documentElement.dataset.theme=theme;\n</script></head><body>\n<button id="theme"></button>\n<main>\n<pre id="term" aria-label="a shared terminal"></pre>\n<div class="facts"><span id="left"></span><span id="right"></span></div>\n<div class="board"><div class="row"><button data-k="grave" data-u="1"><span class="s">~</span><span>`</span></button><button data-k="1" data-u="1"><span class="s">!</span><span>1</span></button><button data-k="2" data-u="1"><span class="s">@</span><span>2</span></button><button data-k="3" data-u="1"><span class="s">#</span><span>3</span></button><button data-k="4" data-u="1"><span class="s">$</span><span>4</span></button><button data-k="5" data-u="1"><span class="s">%</span><span>5</span></button><button data-k="6" data-u="1"><span class="s">^</span><span>6</span></button><button data-k="7" data-u="1"><span class="s">&amp;</span><span>7</span></button><button data-k="8" data-u="1"><span class="s">*</span><span>8</span></button><button data-k="9" data-u="1"><span class="s">(</span><span>9</span></button><button data-k="0" data-u="1"><span class="s">)</span><span>0</span></button><button data-k="minus" data-u="1"><span class="s">_</span><span>-</span></button><button data-k="equals" data-u="1"><span class="s">&#43;</span><span>=</span></button><button data-k="backspace" data-u="2"><span>del</span></button></div><div class="row"><button data-k="tab" data-u="1.5"><span>tab</span></button><button data-k="q" data-u="1"><span>q</span></button><button data-k="w" data-u="1"><span>w</span></button><button data-k="e" data-u="1"><span>e</span></button><button data-k="r" data-u="1"><span>r</span></button><button data-k="t" data-u="1"><span>t</span></button><button data-k="y" data-u="1"><span>y</span></button><button data-k="u" data-u="1"><span>u</span></button><button data-k="i" data-u="1"><span>i</span></button><button data-k="o" data-u="1"><span>o</span></button><button data-k="p" data-u="1"><span>p</span></button><button data-k="lbracket" data-u="1"><span class="s">{</span><span>[</span></button><button data-k="rbracket" data-u="1"><span class="s">}</span><span>]</span></button><button data-k="backslash" data-u="1.5"><span class="s">|</span><span>\\</span></button></div><div class="row"><button data-k="esc" data-u="1.75"><span>esc</span></button><button data-k="a" data-u="1"><span>a</span></button><button data-k="s" data-u="1"><span>s</span></button><button data-k="d" data-u="1"><span>d</span></button><button data-k="f" data-u="1"><span>f</span></button><button data-k="g" data-u="1"><span>g</span></button><button data-k="h" data-u="1"><span>h</span></button><button data-k="j" data-u="1"><span>j</span></button><button data-k="k" data-u="1"><span>k</span></button><button data-k="l" data-u="1"><span>l</span></button><button data-k="semicolon" data-u="1"><span class="s">:</span><span>;</span></button><button data-k="apostrophe" data-u="1"><span class="s">&#34;</span><span>&#39;</span></button><button data-k="enter" data-u="2.25"><span>enter</span></button></div><div class="row"><button data-k="shift" data-u="2.25"><span>shift</span></button><button data-k="z" data-u="1"><span>z</span></button><button data-k="x" data-u="1"><span>x</span></button><button data-k="c" data-u="1"><span>c</span></button><button data-k="v" data-u="1"><span>v</span></button><button data-k="b" data-u="1"><span>b</span></button><button data-k="n" data-u="1"><span>n</span></button><button data-k="m" data-u="1"><span>m</span></button><button data-k="comma" data-u="1"><span class="s">&lt;</span><span>,</span></button><button data-k="dot" data-u="1"><span class="s">&gt;</span><span>.</span></button><button data-k="slash" data-u="1"><span class="s">?</span><span>/</span></button><button data-k="up" data-u="1"><span>↑</span></button><button data-k="shift" data-u="1.75"><span>shift</span></button></div><div class="row"><button data-k="ctrl-c" data-u="1.25"><span>^c</span></button><button data-k="ctrl-d" data-u="1.25"><span>^d</span></button><button data-k="ctrl-l" data-u="1.25"><span>^l</span></button><button data-k="space" data-u="7.5"><span></span></button><button data-k="left" data-u="1"><span>←</span></button><button data-k="down" data-u="1"><span>↓</span></button><button data-k="right" data-u="1"><span>→</span></button><span data-u="0.75"></span></div></div>\n<div class="keys"><div><button data-t="&#34;\\u0003fastfetch\\r&#34;">fastfetch</button><button data-t="&#34;\\u0003htop\\r&#34;">htop</button><button data-t="&#34;\\u0003sl\\r&#34;">sl</button><button data-t="&#34;\\u0003cmatrix\\r&#34;">cmatrix</button><button data-t="&#34;\\u0003cbonsai -li\\r&#34;">cbonsai -li</button><button data-t="&#34;\\u0003nyancat\\r&#34;">nyancat</button><button data-t="&#34;\\u0003figlet hi\\r&#34;">figlet hi</button><button data-t="&#34;\\u0003fortune\\r&#34;">fortune</button><button data-t="&#34;\\u0003clear\\r&#34;">clear</button></div></div>\n</main>\n<script>\nconst term=document.getElementById(\'term\'),toggle=document.getElementById(\'theme\');\nfunction renderTheme(){toggle.textContent=document.documentElement.dataset.theme===\'dark\'?\'light\':\'dark\'}\ntoggle.onclick=()=>{const x=document.documentElement.dataset.theme===\'dark\'?\'light\':\'dark\';document.documentElement.dataset.theme=x;localStorage.setItem(\'theme\',x);renderTheme();if(lastFrame)drawFrame(lastFrame)};renderTheme();\nconst PAL={dark:{ink:[230,237,243],page:[13,17,23],red:[248,81,73]},light:{ink:[31,35,40],page:[255,255,255],red:[207,34,46]}};\nconst prom=[0.2,-1,0.75,0.8,0.65,0.7,0.7,0.85,0.4,-1,0.9,0.95,0.8,0.85,0.85,1];\nconst cssArr=c=>"rgb("+c.join(",")+")";\nfunction xterm(i){if(i>=232){const v=8+(i-232)*10;return[v,v,v]}i-=16;const l=n=>n?55+n*40:0;return[l(Math.floor(i/36)),l(Math.floor(i/6)%6),l(i%6)]}\nfunction tone(c,fg){const t=PAL[document.documentElement.dataset.theme]||PAL.dark;if(c===-1)return cssArr(t.ink);if(c===-2)return fg?cssArr(t.page):null;let p,r,g,b;\n if(c>=16777216){r=c>>16&255;g=c>>8&255;b=c&255}\n else if(c<16){p=prom[c]}\n else{[r,g,b]=xterm(c)}\n if(p===undefined){if(r>120&&r>g*1.6&&r>b*1.6)return cssArr(t.red);p=Math.pow((.2126*r+.7152*g+.0722*b)/255,.8)}\n if(p<0)return cssArr(t.red);if(fg)p=.35+.65*p;return cssArr(t.page.map((v,k)=>Math.round(v+(t.ink[k]-v)*p)))}\nconst esc=s=>s.replace(/[&<>]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;"}[c]));\nlet lastFrame=null;function drawFrame(f){lastFrame=f;const [cx,cy,cv]=f.cursor||[0,0,0];let html="";\n f.lines.forEach((line,y)=>{const cells=[];line.forEach(([t,fg,bg,u])=>{for(const ch of t)cells.push([ch,fg,bg,u])});\n  if(cv&&y===cy)while(cells.length<=cx)cells.push([" ",-1,-2,0]);\n  let i=0;while(i<cells.length){const[,fg,bg,u]=cells[i];const cur=cv&&y===cy&&i===cx;let j=i+1,text=cells[i][0];\n   if(!cur)while(j<cells.length&&!(cv&&y===cy&&j===cx)&&cells[j][1]===fg&&cells[j][2]===bg&&cells[j][3]===u){text+=cells[j][0];j++}\n   if(cur)html+=`<span class="cur">${esc(text)}</span>`;else{const b=tone(bg,false);html+=`<span style="color:${tone(fg,true)}${b?";background:"+b:""}${u?";text-decoration:underline":""}">${esc(text)}</span>`}\n   i=j}\n  html+="\\n"});\n term.innerHTML=html;document.getElementById("left").textContent=f.left||"";document.getElementById("right").textContent=f.right||""}\nlet busy=false;\nasync function update(){if(busy)return;busy=true;try{const r=await fetch(\'/frame?t=\'+Date.now(),{cache:\'no-store\'});if(r.ok)drawFrame(await r.json())}catch(e){}finally{busy=false}}\nupdate();\nlet poller=null;\nconst events=new EventSource(\'/events\');\nevents.onmessage=e=>{try{drawFrame(JSON.parse(e.data));if(poller){clearInterval(poller);poller=null}}catch(_){}};\nevents.onerror=()=>{if(!poller)poller=setInterval(update,100)};\nfunction send(k){fetch(\'/k/\'+encodeURIComponent(k)+\'?to=none\',{cache:\'no-store\'}).then(update)}\ndocument.querySelectorAll(\'[data-u]\').forEach(e=>e.style.width=\'calc(\'+e.dataset.u+\' * 100cqw / 15)\');\ndocument.querySelectorAll(\'button[data-k]\').forEach(b=>b.onclick=()=>send(b.dataset.k));\ndocument.querySelectorAll(\'button[data-t]\').forEach(b=>b.onclick=()=>{const k=b.textContent;if([\'fastfetch\',\'htop\',\'sl\',\'cmatrix\',\'cbonsai -li\',\'nyancat\',\'figlet hi\',\'fortune\',\'clear\'].includes(k))fetch(\'/run/\'+k+\'?to=none\').then(update)});\naddEventListener(\'keydown\',e=>{if(e.metaKey||e.altKey)return;const k=e.ctrlKey&&[\'c\',\'d\',\'l\'].includes(e.key)?\'ctrl-\'+e.key:({\' \':\'space\',\'Enter\':\'enter\',\'Backspace\':\'backspace\',\'Tab\':\'tab\',\'Escape\':\'esc\',\'ArrowUp\':\'up\',\'ArrowDown\':\'down\',\'ArrowLeft\':\'left\',\'ArrowRight\':\'right\',\'-\':\'minus\',\'=\':\'equals\',\'.\':\'dot\',\'/\':\'slash\',\',\':\'comma\',\';\':\'semicolon\',"\'":\'apostrophe\',\'`\':\'grave\',\'[\':\'lbracket\',\']\':\'rbracket\',\'\\\\\':\'backslash\'}[e.key]||e.key.toLowerCase());if(/^[a-z0-9]$/.test(k)||[\'space\',\'enter\',\'backspace\',\'tab\',\'esc\',\'up\',\'down\',\'left\',\'right\',\'ctrl-c\',\'ctrl-d\',\'ctrl-l\',\'minus\',\'equals\',\'dot\',\'slash\',\'comma\',\'semicolon\',\'apostrophe\',\'grave\',\'lbracket\',\'rbracket\',\'backslash\'].includes(k)){e.preventDefault();send(k)}});\n</script></body></html>'

def home_page():
    return SITE_HTML


class Handler(BaseHTTPRequestHandler):
    def log_message(self, fmt, *args):
        print("HTTP:", fmt % args, flush=True)

    def respond(self, status, body=b"", content_type="text/plain; charset=utf-8", extra=None):
        self.send_response(status)
        self.send_header("Content-Type", content_type)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store, max-age=0")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.send_header("Content-Security-Policy", "default-src 'self'; script-src 'unsafe-inline'; style-src 'unsafe-inline'")
        if extra:
            for key, value in extra.items():
                self.send_header(key, value)
        self.end_headers()
        self.wfile.write(body)

    def events(self):
        self.protocol_version = "HTTP/1.1"
        self.send_response(200)
        self.send_header("Content-Type", "text/event-stream; charset=utf-8")
        self.send_header("Cache-Control", "no-cache, no-transform")
        self.send_header("Transfer-Encoding", "chunked")
        self.send_header("X-Content-Type-Options", "nosniff")
        self.end_headers()

        def write_chunk(data):
            self.wfile.write(f"{len(data):x}\r\n".encode() + data + b"\r\n")
            self.wfile.flush()

        revision = -1
        last_sent = 0.0
        try:
            while True:
                if not terminal.wait_for_change(revision, 15):
                    write_chunk(b": keepalive\n\n")
                    continue
                delay = (1 / 30) - (time.monotonic() - last_sent)
                if delay > 0:
                    time.sleep(delay)
                revision, frame = terminal.frame()
                data = b"data: " + json.dumps(frame, separators=(",", ":")).encode() + b"\n\n"
                write_chunk(data)
                last_sent = time.monotonic()
        except (BrokenPipeError, ConnectionResetError, OSError):
            return

    def do_GET(self):
        url = urlsplit(self.path)
        path = unquote(url.path)
        theme = parse_qs(url.query).get("theme", ["dark"])[0]
        if path == "/":
            self.respond(200, home_page().encode(), "text/html; charset=utf-8")
        elif path == "/font.otf":
            with open("/opt/profile-terminal/font.otf", "rb") as font_file:
                self.respond(200, font_file.read(), "font/otf")
        elif path == "/frame":
            _, data = terminal.frame()
            self.respond(200, json.dumps(data, separators=(",", ":")).encode(), "application/json")
        elif path == "/events":
            self.events()
        elif path == "/screen.png":
            self.respond(200, render_screen(theme), "image/png")
        elif path.startswith("/key/") and path.endswith(".png"):
            token = path[5:-4]
            if token not in KEYS and token not in COMMANDS:
                self.respond(404)
            else:
                self.respond(200, render_key(token, theme), "image/png")
        elif path.startswith("/k/") or path.startswith("/run/"):
            token = path.split("/", 2)[2]
            valid = (token in KEYS if path.startswith("/k/") else token in COMMANDS)
            if not valid:
                self.respond(404)
            elif not allowed():
                self.respond(429, b"Too many keys")
            else:
                terminal.send(token)
                if parse_qs(url.query).get("to") == ["none"]:
                    self.respond(204)
                else:
                    self.respond(303, b"", extra={"Location": "https://github.com/carlossvitor"})
        elif path == "/health":
            self.respond(200 if terminal.child.poll() is None else 503,
                         b"ok" if terminal.child.poll() is None else b"shell exited")
        else:
            self.respond(404)

    def do_POST(self):
        if self.path != "/input":
            self.respond(404)
            return
        size = int(self.headers.get("Content-Length", "0"))
        if size < 1 or size > 128:
            self.respond(413)
            return
        try:
            data = json.loads(self.rfile.read(size))
        except (ValueError, UnicodeError):
            self.respond(400)
            return
        token = data.get("key") if isinstance(data, dict) else None
        if not isinstance(token, str) or token not in KEYS:
            self.respond(400)
            return
        if not allowed():
            self.respond(429)
            return
        terminal.send(token)
        self.respond(204)


def main():
    global terminal
    terminal = Terminal()
    server = ThreadingHTTPServer((HOST, PORT), Handler)
    try:
        server.serve_forever()
    finally:
        terminal.child.send_signal(signal.SIGHUP)
        server.server_close()


if __name__ == "__main__":
    main()
