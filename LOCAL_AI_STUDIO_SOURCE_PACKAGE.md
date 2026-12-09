# Local AI Studio — 源码包（第三阶段）

生成日期：2026-12-09

> 本文件由脚本从项目源码**逐字读取**生成，未重新格式化、未重构、未省略任何内容。
> 生成过程只读：未修改任何源码、配置、BAT、模型或历史输出。

## 文件清单

| 文件 | 大小(bytes) | 行数 | SHA-256 | 完整 |
|---|---:|---:|---|---|
| `ui/server.py` | 17445 | 432 | `cc58724efb6ea601935bca801d5218a7aed578d111e4ffe9c56504e41bb22ad3` | 是 |
| `ui/refjob.py` | 21085 | 507 | `97dd0728d52e502d520cf227549a004599e83a8226f991a6064380061f028fa5` | 是 |
| `ui/longjob.py` | 27138 | 700 | `ae67ec66a4df3efe9b40bc51536977c314b869174e7f86eb4084f4c279fbbf7d` | 是 |
| `ui/windowjob.py` | 27675 | 713 | `54592d4fc2ca13eaeafa30b225292030726dfad50b18ec285b8997f7fbdfab24` | 是 |
| `ui/colorjob.py` | 30992 | 785 | `3404e136af8926e6ffd7cdbceabacd54486d42b98cd27389dd940c07af8fed4a` | 是 |
| `启动控制台.bat` | 670 | 25 | `90854576a5f49e9bfc3932487f7906d13dfd040428dbf1d98a9bad42231c1c69` | 是 |
| `长视频.bat` | 692 | 26 | `f21713a9f1a559b10e4a83446c4b8e3b047932938e3f5bff279fc84cbfde3cb4` | 是 |
| `长镜头.bat` | 694 | 26 | `cb530e8ed8af9d08bd25f74d32603714e51f402ddeb5c25cd3d37000c091f5d8` | 是 |
| `锁人物.bat` | 691 | 26 | `064a1f2e7aeadf1b5ea55ee6238bd45895ec2a6d883fecef6dd4a8f458f6b555` | 是 |
| `稳色长视频.bat` | 668 | 23 | `9eb438d3e99b6f681daa87f482f74007f75cfa401e8263071c480026dc52d916` | 是 |
| `long/_test_serve.py` | 1608 | 47 | `53ca126edef1904eb17bf8262d5d2085351fbd9e7f845767c340c4c93f37cf35` | 是 |

---

## 一、五个 Web 服务主源码

### `ui/server.py`

- 文件路径：`D:\aipower\tela\ui/server.py`
- 文件大小：17445 bytes
- 总行数：432
- SHA-256：`cc58724efb6ea601935bca801d5218a7aed578d111e4ffe9c56504e41bb22ad3`
- 是否完整：是（完整文件内容，原始顺序）

````python
"""tela 本地可视化控制台 —— 零依赖，标准库实现。
启动: python ui/server.py   (会自动打开浏览器)
"""
import base64
import json
import os
import shutil
import struct
import subprocess
import threading
import time
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

ROOT = os.path.dirname(os.path.abspath(__file__))
HOME = os.path.dirname(ROOT)
MODELS = os.path.join(HOME, "models")
OUTPUTS = os.path.join(HOME, "outputs")
LOGS = os.path.join(HOME, "logs")
UPLOADS = os.path.join(HOME, "uploads")
FFMPEG_BIN = os.path.join(
    os.environ.get("LOCALAPPDATA", ""),
    "Microsoft", "WinGet", "Packages",
    "Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe", "ffmpeg-9.1-full_build", "bin",
)

for d in (OUTPUTS, LOGS, UPLOADS):
    os.makedirs(d, exist_ok=True)

JOBS = {}
LOCK = threading.Lock()


def find_tela():
    for c in (os.path.join(HOME, "tela.exe"), os.path.join(HOME, "bin", "tela.exe")):
        if os.path.exists(c):
            return c
    for base, _dirs, files in os.walk(HOME):
        if base.count(os.sep) - HOME.count(os.sep) > 2:
            continue
        for f in files:
            if f.lower() == "tela.exe":
                return os.path.join(base, f)
    return None


def list_models():
    """扫描可用的 DiT checkpoint 与 LoRA"""
    ckpts, loras = [], []
    for sub, bucket in (("diffusion_models", ckpts), ("loras", loras)):
        p = os.path.join(MODELS, sub)
        if not os.path.isdir(p):
            continue
        for f in sorted(os.listdir(p)):
            if f.endswith(".safetensors"):
                bucket.append({"file": f, "size": os.path.getsize(os.path.join(p, f))})
    return ckpts, loras


def image_size(path):
    """只读文件头，拿宽高。PNG / JPEG / GIF。"""
    try:
        with open(path, "rb") as f:
            b = f.read(64 * 1024)
    except OSError:
        return 0, 0
    if b[:8] == b"\x89PNG\r\n\x1a\n" and len(b) >= 24:
        return struct.unpack(">II", b[16:24])
    if b[:6] in (b"GIF87a", b"GIF89a") and len(b) >= 10:
        w, h = struct.unpack("<HH", b[6:10])
        return w, h
    if b[:2] == b"\xff\xd8":
        i = 2
        sof = (0xC0, 0xC1, 0xC2, 0xC3, 0xC5, 0xC6, 0xC7, 0xC9, 0xCA, 0xCB, 0xCD, 0xCE, 0xCF)
        while i < len(b) - 9:
            if b[i] != 0xFF:
                i += 1
                continue
            m = b[i + 1]
            if m in sof:
                h, w = struct.unpack(">HH", b[i + 5:i + 9])
                return w, h
            if m in (0xD8, 0xD9) or 0xD0 <= m <= 0xD7:
                i += 2
                continue
            seg = struct.unpack(">H", b[i + 2:i + 4])[0]
            i += 2 + seg
    return 0, 0


def snap32(v):
    return max(32, int(round(v / 32.0)) * 32)


def fit_size(w, h, target_px):
    """按原图比例，缩放到目标像素面积，宽高取 32 的倍数。"""
    if not w or not h:
        return 0, 0
    ratio = w / h
    hh = (target_px / ratio) ** 0.5
    ww = hh * ratio
    return snap32(ww), snap32(hh)


def env():
    e = os.environ.copy()
    e["TELA_MODELS"] = MODELS
    e["TELA_OUTPUT_DIR"] = OUTPUTS
    if os.path.isdir(FFMPEG_BIN):
        e["PATH"] = FFMPEG_BIN + os.pathsep + e.get("PATH", "")
    e["PYTHONIOENCODING"] = "utf-8"
    return e


FL2VA_CKPT = "minimax_h3_fl2va_pruned_int8_convrot.safetensors"
REF_CKPT = "minimax_h3_ref2va_pruned_int8_convrot.safetensors"
IMG_CKPT = "minimax_h3_image_pruned_int8_convrot.safetensors"
IMG_VAE = "minimax_h3_image_vae_fp16.safetensors"

ANYFLOW_T2V_LORA = "anyflow2_h3_t2va_33b_4step_bf16.safetensors"
ANYFLOW_REF_LORA = "anyflow2_h3_ref2va_33b_4step_bf16.safetensors"
PI2_DWD_ADAPTER = "pi_h3_1_5_2step_dwd_adapter_int8_convrot.safetensors"
TURBO8_LORA = "minimax_h3_fl2v_turbo_8step_v1.0_comfyui_bf16.safetensors"
KNOTS_8 = "1.0,0.976744,0.947368,0.909091,0.857143,0.782609,0.666667,0.461538,0.0"


def ref_prompt(subject, scene, extra=""):
    """Ref2VA 要六段式结构化提示词，这里按用户填的两句话自动拼出来。"""
    s = subject.strip() or "the person from <Picture 1>"
    sc = scene.strip() or "a quiet sunlit room"
    return (
        "subject_definitions: <Subject 1>: " + s +
        ", keeping the exact face, facial features, hairstyle, skin tone and body proportions from <Picture 1>.\n"
        "summary: <Subject 1> " + sc + ".\n"
        "retention_analysis: The identity of <Subject 1> must remain identical in every frame: same face, "
        "same hairstyle, same body. No age change, no face drift, no identity swap.\n"
        "detailed_description: <Subject 1> " + sc + ". Natural motion, steady camera, consistent lighting. " +
        (extra.strip() or "") + "\n"
        "overall_soundscape: Natural ambience matching the scene. No background music.\n"
        "non_diegetic_music: N/A"
    )


def build_cmd(p):
    exe = find_tela()
    if not exe:
        raise RuntimeError("找不到 tela.exe")

    mode = (p.get("mode") or "video").lower()
    if mode in ("anyflow_t2v", "anyflow_ref", "pi2", "frames"):
        ckpt = REF_CKPT if mode == "anyflow_ref" else FL2VA_CKPT
    else:
        ckpt = p.get("checkpoint") or FL2VA_CKPT
    if mode == "ref":
        ckpt = REF_CKPT
    elif mode == "image":
        ckpt = IMG_CKPT

    w = snap32(int(p.get("width") or 960))
    h = snap32(int(p.get("height") or 544))
    limit = 4400 if mode == "image" else 1400
    if w * h > limit * limit:
        raise RuntimeError("分辨率太大，8G 显存扛不住，请降低尺寸")
    if mode == "image":
        frames = "1"
    elif p.get("seconds"):
        sec = float(p["seconds"])
        total = int(round(sec * 24))
        k = max(1, int(round((total - 5) / 17.0)))
        frames = str(17 * k + 5)
    else:
        frames = str(int(p.get("frames") or 73))
    seed = str(int(p.get("seed") if p.get("seed") not in (None, "") else -1))

    if mode in ("ref", "anyflow_ref"):
        prompt = ref_prompt(p.get("ref_subject") or "", p.get("ref_scene") or "",
                            p.get("prompt") or "")
    else:
        prompt = (p.get("prompt") or "").strip()
    if not prompt:
        raise RuntimeError("提示词不能为空")

    # 音频：模型会自己乱发挥，必须显式告诉它要不要音乐/人声
    audio_mode = (p.get("audio_mode") or ("mute" if mode == "image" else "ambient")).lower()
    if audio_mode == "mute":
        audio_arg = "none"
    elif audio_mode == "file" and p.get("audio_path"):
        audio_arg = p["audio_path"]
    else:
        audio_arg = "generate"
        if "non_diegetic_music" not in prompt.lower():
            scape = (p.get("soundscape") or "").strip() or (
                "Natural ambience that matches the scene, quiet and gentle."
            )
            prompt = (prompt.rstrip() + "\n\noverall_soundscape: " + scape +
                      " No background music.\nnon_diegetic_music: N/A")

    cmd = [exe, "render", "--checkpoint", ckpt]
    cmd += ["--quant", "dit=int8"]
    if mode != "pi2":
        cmd += ["--quant", "vae-video-dec=int8"]

    if mode == "anyflow_t2v":
        # 显式写全参数，绕开 presets/anyflow2-t2va.txt 里不存在的 checkpoint 名
        cmd += ["--lora", ANYFLOW_T2V_LORA + ":1.0:fold",
                "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3",
                "--steps", "4", "--spark", "on"]
    elif mode == "anyflow_ref":
        cmd += ["--lora", ANYFLOW_REF_LORA + ":1.0:fold",
                "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3",
                "--steps", "4", "--spark", "on"]
    elif mode == "pi2":
        cmd += ["--lora", "none", "--sampler", "piflow", "--steps", "2",
                "--shift", "12/3", "--spark", "on",
                "--dwd-adapter", PI2_DWD_ADAPTER]
    elif mode == "frames":
        cmd += ["--lora", TURBO8_LORA + ":1.0",
                "--sampler", "euler", "--cfg", "1.0", "--shift", "6/3",
                "--knots", KNOTS_8]
    else:
        speed = str(p.get("speed") or "4")
        lora_file = (p.get("lora_file") or "").strip()
        if speed in ("4", "8") and lora_file:
            cmd += ["--lora", f"{lora_file}:1.0"]
            cmd += ["--sampler", "euler", "--cfg", "1.0", "--shift", "6/3"]
            if speed == "4":
                cmd += ["--steps", "4"]
            else:
                cmd += ["--knots", KNOTS_8]
        else:
            cmd += ["--lora", "none", "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3"]
            cmd += ["--steps", str(int(p.get("steps") or 25))]

    if mode in ("ref", "anyflow_ref") and p.get("ref_image"):
        cmd += ["--ref", str(p["ref_image"]) + (":0.92mp" if ":" not in str(p["ref_image"]) else "")]
    if mode == "frames":
        if p.get("first_frame"):
            cmd += ["--first-frame", p["first_frame"]]
        if p.get("last_frame"):
            cmd += ["--last-frame", p["last_frame"]]
    elif p.get("first_frame"):
        cmd += ["--first-frame", p["first_frame"]]

    cmd += ["--size", f"{w}x{h}", "--frames", frames, "--seed", seed]
    if int(frames) > 141:
        cmd += ["--window-frames", "141", "--window-overlap", "39", "--window-blend", "warmup:4:5"]
    cmd += ["--audio", audio_arg]
    cmd += ["--vram-budget", str(p.get("vram") or "8gb")]

    if mode == "image":
        ext = ".png"
        if p.get("image_vae", True):
            cmd += ["--image-vae", "auto"]
    else:
        ext = ".mp4"
    out = os.path.join(OUTPUTS, f"tela_{int(time.time())}_{uuid.uuid4().hex[:4]}{ext}")
    cmd += ["--prompt", prompt, "-o", out]
    return cmd, out


def run_job(job_id):
    job = JOBS[job_id]
    log_path = job["log"]
    try:
        with open(log_path, "a", encoding="utf-8", errors="replace") as lf:
            lf.write("$ " + " ".join(job["cmd"]) + "\n\n")
            lf.flush()
            proc = subprocess.Popen(
                job["cmd"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                env=env(), cwd=HOME, bufsize=0,
                creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0),
            )
            job["proc"] = proc
            for raw in iter(proc.stdout.readline, b""):
                lf.write(raw.decode("utf-8", "replace"))
                lf.flush()
            proc.wait()
            job["code"] = proc.returncode
            lf.write(f"\n[退出码 {proc.returncode}]\n")
    except Exception as e:
        with open(log_path, "a", encoding="utf-8", errors="replace") as lf:
            lf.write(f"\n[错误] {e}\n")
        job["code"] = -1
    job["status"] = "完成" if job.get("code") == 0 and os.path.exists(job["out"]) else "失败"
    job["ended"] = time.time()


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def _json(self, obj, code=200):
        self._send(code, json.dumps(obj, ensure_ascii=False))

    def do_GET(self):
        u = urlparse(self.path)
        q = parse_qs(u.query)
        if u.path in ("/", "/index.html"):
            with open(os.path.join(ROOT, "index.html"), "rb") as f:
                return self._send(200, f.read(), "text/html; charset=utf-8")
        if u.path == "/api/state":
            ckpts, loras = list_models()
            return self._json({
                "tela": find_tela(),
                "checkpoints": ckpts,
                "loras": loras,
                "jobs": [{k: v for k, v in j.items() if k in ("id", "status", "out", "started", "prompt", "w", "h")}
                         for j in sorted(JOBS.values(), key=lambda x: x["started"], reverse=True)],
                "gpu": gpu_info(),
            })
        if u.path == "/api/log":
            jid = q.get("id", [""])[0]
            off = int(q.get("offset", ["0"])[0])
            job = JOBS.get(jid)
            if not job:
                return self._json({"text": "", "offset": off, "status": "无此任务", "done": True})
            try:
                with open(job["log"], "r", encoding="utf-8", errors="replace") as f:
                    f.seek(off)
                    text = f.read()
                    new_off = f.tell()
            except FileNotFoundError:
                text, new_off = "", off
            return self._json({"text": text, "offset": new_off, "status": job["status"], "out": job["out"],
                               "done": job["status"] in ("完成", "失败")})
        if u.path.startswith("/outputs/") or u.path.startswith("/uploads/"):
            folder = OUTPUTS if u.path.startswith("/outputs/") else UPLOADS
            p = os.path.join(folder, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            ext = os.path.splitext(p)[1].lower()
            ctype = ("video/mp4" if ext == ".mp4" else "image/png" if ext == ".png"
                     else "image/jpeg" if ext in (".jpg", ".jpeg") else "application/octet-stream")
            with open(p, "rb") as f:
                data = f.read()
            return self._send(200, data, ctype)
        return self._send(404, "not found", "text/plain")

    def do_POST(self):
        u = urlparse(self.path)
        length = int(self.headers.get("Content-Length") or 0)
        raw = self.rfile.read(length) if length else b"{}"
        try:
            data = json.loads(raw.decode("utf-8"))
        except Exception:
            data = {}

        if u.path == "/api/upload":
            b64 = data.get("data", "")
            if "," in b64:
                b64 = b64.split(",", 1)[1]
            ext = data.get("ext") or ".png"
            name = f"{int(time.time())}_{uuid.uuid4().hex[:6]}{ext}"
            path = os.path.join(UPLOADS, name)
            with open(path, "wb") as f:
                f.write(base64.b64decode(b64))
            w, h = image_size(path)
            return self._json({"path": path, "url": "/uploads/" + name, "w": w, "h": h,
                               "fit": dict(zip(("w", "h"), fit_size(w, h, 500000)))})
        if u.path == "/api/fit":
            w, h = int(data.get("w") or 0), int(data.get("h") or 0)
            px = int(data.get("px") or 500000)
            fw, fh = fit_size(w, h, px)
            return self._json({"w": fw, "h": fh})
        if u.path == "/api/start":
            try:
                cmd, out = build_cmd(data)
            except Exception as e:
                return self._json({"error": str(e)}, 400)
            jid = uuid.uuid4().hex[:8]
            JOBS[jid] = {
                "id": jid, "cmd": cmd, "out": out, "status": "运行中",
                "started": time.time(), "log": os.path.join(LOGS, f"{jid}.log"),
                "prompt": (data.get("prompt") or "")[:80],
                "w": data.get("width"), "h": data.get("height"), "proc": None,
            }
            threading.Thread(target=run_job, args=(jid,), daemon=True).start()
            return self._json({"id": jid})
        if u.path == "/api/stop":
            job = JOBS.get(data.get("id", ""))
            if job and job.get("proc"):
                try:
                    job["proc"].kill()
                except Exception:
                    pass
                return self._json({"ok": True})
            return self._json({"ok": False})
        return self._send(404, "not found", "text/plain")


def gpu_info():
    try:
        out = subprocess.run(
            ["nvidia-smi", "--query-gpu=name,memory.used,memory.total,utilization.gpu",
             "--format=csv,noheader,nounits"],
            capture_output=True, text=True, timeout=6,
            creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0),
        )
        n, used, total, util = [x.strip() for x in out.stdout.strip().splitlines()[0].split(",")]
        return {"name": n, "used": int(used), "total": int(total), "util": int(util)}
    except Exception:
        return None


if __name__ == "__main__":
    import webbrowser
    port = int(os.environ.get("TELA_UI_PORT", "7861"))
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", port), Handler)
    except OSError:
        print(f"port {port} already in use, opening page.")
        webbrowser.open(f"http://127.0.0.1:{port}")
        raise SystemExit(0)
    print(f"tela console: http://127.0.0.1:{port}")
    print(f"tela.exe: {find_tela()}")
    print("close this window to stop the server.", flush=True)
    if os.environ.get("TELA_UI_NO_BROWSER") != "1":
        threading.Timer(1.2, lambda: webbrowser.open(f"http://127.0.0.1:{port}")).start()
    srv.serve_forever()
````

---

### `ui/refjob.py`

- 文件路径：`D:\aipower\tela\ui/refjob.py`
- 文件大小：21085 bytes
- 总行数：507
- SHA-256：`97dd0728d52e502d520cf227549a004599e83a8226f991a6064380061f028fa5`
- 是否完整：是（完整文件内容，原始顺序）

````python
"""锁住长相 · 生成视频 —— 极简独立窗口，端口 7864。
只做一件事：传一张人脸照片 + 写一句提示词，人物长相保持不变。
"""
import base64
import json
import os
import struct
import subprocess
import threading
import time
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

ROOT = os.path.dirname(os.path.abspath(__file__))
HOME = os.path.dirname(ROOT)
MODELS = os.path.join(HOME, "models")
OUTPUTS = os.path.join(HOME, "outputs")
LOGS = os.path.join(HOME, "logs")
UPLOADS = os.path.join(HOME, "refup")
LSEGS = os.path.join(HOME, "refup", "long_segs")
LSTATE = os.path.join(HOME, "refup", "long_state.json")
FFMPEG_BIN = os.path.join(
    os.environ.get("LOCALAPPDATA", ""), "Microsoft", "WinGet", "Packages",
    "Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe", "ffmpeg-9.1-full_build", "bin",
)
for d in (OUTPUTS, LOGS, UPLOADS, LSEGS):
    os.makedirs(d, exist_ok=True)

CKPT = "minimax_h3_ref2va_pruned_int8_convrot.safetensors"
LORA = "minimax_h3_fl2v_turbo_4step_v1.0_768p_comfyui_bf16.safetensors"

# 高中低三档：低=快，中=均衡，高=清晰（8 步 + 更大画布）
TIERS = {
    "low":  {"px": 250000, "steps": 4, "label": "低"},
    "mid":  {"px": 520000, "steps": 4, "label": "中"},
    "high": {"px": 920000, "steps": 8, "label": "高"},
}
KNOTS8 = "1.0,0.976744,0.947368,0.909091,0.857143,0.782609,0.666667,0.461538,0.0"

JOBS = {}
LONG_JOBS = {}
LOCK = threading.Lock()


def tela_exe():
    p = os.path.join(HOME, "bin", "tela.exe")
    return p if os.path.exists(p) else "tela.exe"


def ff(name):
    p = os.path.join(FFMPEG_BIN, name)
    return p if os.path.exists(p) else name


def snap32(v):
    return max(32, int(round(v / 32.0)) * 32)


def fit(w, h, px=480000):
    """按参考图比例算输出尺寸，像素面积控制显存"""
    if not w or not h:
        return 832, 480
    r = w / h
    hh = (px / r) ** 0.5
    return snap32(hh * r), snap32(hh)


def image_size(path):
    try:
        with open(path, "rb") as f:
            b = f.read(64 * 1024)
    except OSError:
        return 0, 0
    if b[:8] == b"\x89PNG\r\n\x1a\n" and len(b) >= 24:
        return struct.unpack(">II", b[16:24])
    if b[:6] in (b"GIF87a", b"GIF89a") and len(b) >= 10:
        w, h = struct.unpack("<HH", b[6:10])
        return w, h
    if b[:2] == b"\xff\xd8":
        i = 2
        sof = (0xC0, 0xC1, 0xC2, 0xC3, 0xC5, 0xC6, 0xC7, 0xC9, 0xCA, 0xCB, 0xCD, 0xCE, 0xCF)
        while i < len(b) - 9:
            if b[i] != 0xFF:
                i += 1
                continue
            m = b[i + 1]
            if m in sof:
                h, w = struct.unpack(">HH", b[i + 5:i + 9])
                return w, h
            if m in (0xD8, 0xD9) or 0xD0 <= m <= 0xD7:
                i += 2
                continue
            i += 2 + struct.unpack(">H", b[i + 2:i + 4])[0]
    return 0, 0


def env():
    e = os.environ.copy()
    e["TELA_MODELS"] = MODELS
    if os.path.isdir(FFMPEG_BIN):
        e["PATH"] = FFMPEG_BIN + os.pathsep + e.get("PATH", "")
    e["PYTHONIOENCODING"] = "utf-8"
    return e


def build_prompt(scene):
    """用户只写一句自然语言，这里自动补成 Ref2VA 要的六段式"""
    sc = scene.strip()
    return (
        "subject_definitions: <Subject 1>: the exact same person as <Picture 1>, keeping the identical face, "
        "facial features, hairstyle, skin tone and body proportions.\n"
        "summary: <Subject 1> " + sc + ".\n"
        "retention_analysis: The identity of <Subject 1> must stay identical in every frame: same face, "
        "same hairstyle, same body proportions. No face drift, no identity swap, no age change.\n"
        "detailed_description: " + sc + ". Natural motion, steady camera, consistent lighting.\n"
        "overall_soundscape: Natural ambience matching the scene. No background music.\n"
        "non_diegetic_music: N/A"
    )


def sec_to_frames(sec):
    """秒数 -> 17k+5 帧（tela 的帧数约束）"""
    total = int(round(float(sec) * 24))
    k = max(1, int(round((total - 5) / 17.0)))
    return 17 * k + 5


def build_cmd(p, out):
    ref = p.get("image") or ""
    tier = TIERS.get(str(p.get("tier") or "mid"), TIERS["mid"])
    w, h = fit(int(p.get("img_w") or 0), int(p.get("img_h") or 0), tier["px"])
    seed = str(int(p.get("seed") if p.get("seed") not in (None, "") else -1))
    cmd = [tela_exe(), "render", "--checkpoint", CKPT,
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8",
           "--lora", LORA + ":1.0", "--sampler", "euler", "--cfg", "1.0",
           "--shift", "6/3"]
    if tier["steps"] == 8:
        cmd += ["--knots", KNOTS8]
    else:
        cmd += ["--steps", str(tier["steps"])]
    frames = sec_to_frames(p.get("seconds") or 3)
    cmd += ["--ref", ref + ":0.92mp",
            "--size", "%dx%d" % (w, h), "--frames", str(frames), "--seed", seed]
    if frames > 141:
        cmd += ["--window-frames", "141", "--window-overlap", "39",
                "--window-blend", "warmup:4:5"]
    cmd += ["--audio", "none", "--vram-budget", "8gb",
            "--prompt", build_prompt(p.get("prompt") or ""), "-o", out]
    return cmd, out, w, h


def run_job(jid):
    job = JOBS[jid]
    try:
        with open(job["log"], "a", encoding="utf-8", errors="replace") as lf:
            lf.write("$ " + " ".join(job["cmd"]) + "\n\n")
            lf.flush()
            proc = subprocess.Popen(job["cmd"], stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                                    env=env(), cwd=HOME, bufsize=0,
                                    creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
            job["proc"] = proc
            for raw in iter(proc.stdout.readline, b""):
                lf.write(raw.decode("utf-8", "replace"))
                lf.flush()
            proc.wait()
            job["code"] = proc.returncode
    except Exception as e:
        with open(job["log"], "a", encoding="utf-8", errors="replace") as lf:
            lf.write("\n[错误] %s\n" % e)
        job["code"] = -1
    job["status"] = "完成" if job.get("code") == 0 and os.path.exists(job["out"]) else "失败"
    job["ended"] = time.time()


# ---------------- 稳色长视频：每段锁人物 + 亮度拉回基准 ----------------
def seg_avg_rgb(path):
    try:
        out = subprocess.run(
            [ff("ffmpeg.exe"), "-v", "error", "-i", path,
             "-vf", "scale=1:1:flags=area", "-f", "rawvideo", "-pix_fmt", "rgb24", "-"],
            capture_output=True, timeout=600,
            creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0)).stdout
    except Exception:
        return None
    if len(out) < 3:
        return None
    n = len(out) // 3
    return tuple(sum(out[i * 3 + c] for i in range(n)) / n for c in range(3))


def color_fix(src, dst, target, lo=0.65, hi=1.85):
    cur = seg_avg_rgb(src)
    if not cur or not target:
        return False
    c = sum(cur) / 3.0
    t = sum(target) / 3.0
    if c < 1:
        return False
    g = min(max(t / c, lo), hi)
    if abs(g - 1.0) < 0.02:
        return False
    e = "clip(val*%.4f,0,255)" % g
    try:
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-i", src,
                        "-vf", "lutrgb=r='%s':g='%s':b='%s'" % (e, e, e),
                        "-c:v", "libx264", "-crf", "16", "-pix_fmt", "yuv420p", "-an", dst],
                       capture_output=True, timeout=1800,
                       creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    except Exception:
        return False
    return os.path.exists(dst) and os.path.getsize(dst) > 20000


def logline(job, msg):
    with open(job["log"], "a", encoding="utf-8", errors="replace") as f:
        f.write(time.strftime("[%H:%M:%S] ") + msg + "\n")
    job["msg"] = msg


def load_lstate():
    try:
        with open(LSTATE, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return {}


def save_lstate(d):
    tmp = LSTATE + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(d, f, ensure_ascii=False, indent=1)
    os.replace(tmp, LSTATE)


def long_loop(jid):
    job = LONG_JOBS[jid]
    p = job["params"]
    try:
        minutes = float(p.get("minutes") or 1)
        total = max(1, int(round(minutes * 60 / 3.0)))
        key = json.dumps([p.get("image"), p.get("prompt"), p.get("tier")], sort_keys=True)

        st = load_lstate()
        if st.get("key") != key:
            if os.path.isdir(LSEGS) and os.listdir(LSEGS):
                arch = LSEGS + "_" + time.strftime("%m%d_%H%M%S")
                try:
                    os.replace(LSEGS, arch)
                    os.makedirs(LSEGS, exist_ok=True)
                    logline(job, "换了图或提示词，旧分段归档为 " + os.path.basename(arch))
                except Exception as e:
                    logline(job, "归档旧分段失败：%s" % e)
            st = {"key": key, "done": 0, "base_rgb": None}
            save_lstate(st)

        base_rgb = st.get("base_rgb")
        done = int(st.get("done") or 0)
        job["total"] = total
        job["done"] = done
        if done:
            logline(job, "接着上次继续：已完成 %d/%d 段" % (done, total))
        else:
            logline(job, "开始：%d 段 × 3 秒 = %.1f 分钟" % (total, minutes))

        used = []
        for idx in range(1, total + 1):
            if job.get("stop"):
                logline(job, "已停止，重新打开会从第 %d 段接着跑" % (done + 1))
                job["status"] = "已停止"
                return
            out = os.path.join(LSEGS, "lseg_%04d.mp4" % idx)
            fixed = out.replace(".mp4", "_fix.mp4")

            if idx <= done and os.path.exists(out) and os.path.getsize(out) > 20000:
                used.append(fixed if os.path.exists(fixed) else out)
                continue

            one = dict(p)
            base_seed = int(p.get("seed") or -1)
            one["seed"] = (base_seed + idx) if base_seed > 0 else -1
            cmd, out, w, h = build_cmd(one, out)
            logline(job, "第 %d/%d 段渲染中…" % (idx, total))
            try:
                r = subprocess.run(cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                                   env=env(), cwd=HOME, timeout=1800,
                                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
                rc = r.returncode
            except subprocess.TimeoutExpired:
                logline(job, "第 %d 段超时（30 分钟），停止" % idx)
                job["status"] = "失败"
                return
            if rc != 0 or not os.path.exists(out) or os.path.getsize(out) < 20000:
                logline(job, "第 %d 段失败，状态已保存，下次从这里接着跑" % idx)
                job["status"] = "失败"
                return

            if idx == 1:
                base_rgb = seg_avg_rgb(out)
                if base_rgb:
                    st["base_rgb"] = list(base_rgb)
                    logline(job, "基准亮度已定：%.1f" % (sum(base_rgb) / 3))
                used.append(out)
            elif base_rgb:
                before = seg_avg_rgb(out) or (0, 0, 0)
                if color_fix(out, fixed, base_rgb):
                    after = seg_avg_rgb(fixed) or (0, 0, 0)
                    used.append(fixed)
                    logline(job, "第 %d 段亮度 %.1f → %.1f（基准 %.1f）" % (
                        idx, sum(before) / 3, sum(after) / 3, sum(base_rgb) / 3))
                else:
                    used.append(out)
                    logline(job, "第 %d 段亮度已在基准附近" % idx)
            else:
                used.append(out)

            st["done"] = idx
            save_lstate(st)
            job["done"] = idx

        if job.get("stop"):
            job["status"] = "已停止"
            return

        lst = os.path.join(LSEGS, "concat.txt")
        with open(lst, "w", encoding="utf-8") as f:
            for x in used:
                f.write("file '%s'\n" % x.replace("\\", "/"))
        final = os.path.join(OUTPUTS, "ref_long_%d_%s.mp4" % (int(time.time()), uuid.uuid4().hex[:4]))
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-f", "concat", "-safe", "0",
                        "-i", lst, "-c:v", "libx264", "-crf", "18", "-pix_fmt", "yuv420p",
                        "-an", final], capture_output=True, timeout=3600)
        if os.path.exists(final):
            job["out"] = final
            job["status"] = "完成"
            logline(job, "拼接完成：%s" % os.path.basename(final))
        else:
            job["status"] = "失败"
    except Exception as e:
        logline(job, "[错误] %s" % e)
        job["status"] = "失败"


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        u = urlparse(self.path)
        q = parse_qs(u.query)
        if u.path in ("/", "/index.html"):
            with open(os.path.join(ROOT, "refjob.html"), "rb") as f:
                return self._send(200, f.read(), "text/html; charset=utf-8")
        if u.path == "/api/long/start":
            return self._send(405, json.dumps({"error": "use POST"}))
        if u.path == "/api/long":
            jid = q.get("id", [""])[0]
            off = int(q.get("offset", ["0"])[0])
            job = LONG_JOBS.get(jid)
            if not job:
                return self._send(200, json.dumps({"text": "", "offset": off, "status": "无任务", "done": True}))
            try:
                with open(job["log"], "r", encoding="utf-8", errors="replace") as f:
                    f.seek(off)
                    text = f.read()
                    new_off = f.tell()
            except FileNotFoundError:
                text, new_off = "", off
            return self._send(200, json.dumps({
                "text": text, "offset": new_off, "status": job["status"],
                "done": job["status"] in ("完成", "失败"),
                "out": job["out"], "done_n": job["done"], "total": job["total"],
            }, ensure_ascii=False))
        if u.path == "/api/log":
            jid = q.get("id", [""])[0]
            off = int(q.get("offset", ["0"])[0])
            job = JOBS.get(jid)
            if not job:
                return self._send(200, json.dumps({"text": "", "offset": off, "status": "无任务", "done": True}))
            try:
                with open(job["log"], "r", encoding="utf-8", errors="replace") as f:
                    f.seek(off)
                    text = f.read()
                    new_off = f.tell()
            except FileNotFoundError:
                text, new_off = "", off
            return self._send(200, json.dumps({
                "text": text, "offset": new_off, "status": job["status"], "out": job["out"],
                "done": job["status"] in ("完成", "失败"),
                "size": job.get("size", ""),
            }, ensure_ascii=False))
        if u.path.startswith("/outputs/") or u.path.startswith("/refup/"):
            folder = OUTPUTS if u.path.startswith("/outputs/") else UPLOADS
            p = os.path.join(folder, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            ext = os.path.splitext(p)[1].lower()
            ctype = ("video/mp4" if ext == ".mp4" else "image/png" if ext == ".png"
                     else "image/jpeg" if ext in (".jpg", ".jpeg") else "application/octet-stream")
            with open(p, "rb") as f:
                return self._send(200, f.read(), ctype)
        return self._send(404, "not found", "text/plain")

    def do_POST(self):
        u = urlparse(self.path)
        n = int(self.headers.get("Content-Length") or 0)
        raw = self.rfile.read(n) if n else b"{}"
        try:
            data = json.loads(raw.decode("utf-8"))
        except Exception:
            data = {}

        if u.path == "/api/upload":
            b64 = data.get("data", "")
            if "," in b64:
                b64 = b64.split(",", 1)[1]
            ext = data.get("ext") or ".png"
            path = os.path.join(UPLOADS, "%d_%s%s" % (int(time.time()), uuid.uuid4().hex[:6], ext))
            with open(path, "wb") as f:
                f.write(base64.b64decode(b64))
            w, h = image_size(path)
            sizes = {}
            for k, t in TIERS.items():
                fw, fh = fit(w, h, t["px"])
                sizes[k] = "%dx%d" % (fw, fh)
            return self._send(200, json.dumps({"path": path, "w": w, "h": h, "sizes": sizes},
                                              ensure_ascii=False))
        if u.path == "/api/long/stop":
            jid = data.get("id") or ""
            job = LONG_JOBS.get(jid)
            if job:
                job["stop"] = True
                return self._send(200, json.dumps({"ok": True}))
            return self._send(404, json.dumps({"ok": False}))
        if u.path == "/api/long/start":
            img = data.get("image") or ""
            prompt = (data.get("prompt") or "").strip()
            minutes = float(data.get("minutes") or 1)
            if not img or not os.path.exists(img):
                return self._send(400, json.dumps({"error": "先选一张照片"}, ensure_ascii=False))
            if not prompt:
                return self._send(400, json.dumps({"error": "写一句她/他在做什么"}, ensure_ascii=False))
            jid = uuid.uuid4().hex[:8]
            LONG_JOBS[jid] = {
                "id": jid, "params": dict(data), "status": "运行中", "out": "",
                "log": os.path.join(LOGS, "reflong_%s.log" % jid),
                "done": 0, "total": max(1, int(round(minutes * 60 / 3.0))), "msg": "", "stop": False,
            }
            threading.Thread(target=long_loop, args=(jid,), daemon=True).start()
            return self._send(200, json.dumps({"id": jid, "segs": LONG_JOBS[jid]["total"]}))
        if u.path == "/api/start":
            img = data.get("image") or ""
            prompt = (data.get("prompt") or "").strip()
            if not img or not os.path.exists(img):
                return self._send(400, json.dumps({"error": "先选一张人脸照片"}, ensure_ascii=False))
            if not prompt:
                return self._send(400, json.dumps({"error": "写一句你想要的动作或场景"}, ensure_ascii=False))
            out = os.path.join(OUTPUTS, "ref_%d_%s.mp4" % (int(time.time()), uuid.uuid4().hex[:4]))
            cmd, out, w, h = build_cmd(data, out)
            jid = uuid.uuid4().hex[:8]
            JOBS[jid] = {"id": jid, "cmd": cmd, "out": out, "status": "运行中",
                         "log": os.path.join(LOGS, "ref_%s.log" % jid),
                         "size": "%dx%d" % (w, h), "proc": None, "started": time.time()}
            threading.Thread(target=run_job, args=(jid,), daemon=True).start()
            return self._send(200, json.dumps({"id": jid, "size": "%dx%d" % (w, h)}))
        return self._send(404, "not found", "text/plain")


if __name__ == "__main__":
    import atexit
    import webbrowser
    port = int(os.environ.get("TELA_REF_PORT", "7864"))
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", port), Handler)
    except OSError:
        webbrowser.open(f"http://127.0.0.1:{port}")
        raise SystemExit(0)
    print("=" * 56)
    print("  锁住长相 · 生成视频   http://127.0.0.1:%d" % port)
    print("  关闭这个窗口 = 停止服务 + 释放显存")
    print("=" * 56, flush=True)
    if os.environ.get("TELA_UI_NO_BROWSER") != "1":
        threading.Timer(1.2, lambda: webbrowser.open(f"http://127.0.0.1:{port}")).start()
    try:
        srv.serve_forever()
    finally:
        for j in LONG_JOBS.values():
            j["stop"] = True
        for j in JOBS.values():
            p = j.get("proc")
            if p and p.poll() is None:
                try:
                    p.kill()
                except Exception:
                    pass
````

---

### `ui/longjob.py`

- 文件路径：`D:\aipower\tela\ui/longjob.py`
- 文件大小：27138 bytes
- 总行数：700
- SHA-256：`ae67ec66a4df3efe9b40bc51536977c314b869174e7f86eb4084f4c279fbbf7d`
- 是否完整：是（完整文件内容，原始顺序）

````python
"""tela 长视频链式生成器 —— 独立进程，端口 7862，完全不碰原来的控制台。

原理：每一段生成完成后抽出最后一帧，作为下一段的首帧，一段接一段串起来。
状态写进 state.json，中途断了重开还能接着跑。
"""
import base64
import json
import os
import shutil
import struct
import subprocess
import threading
import time
import urllib.error
import urllib.request
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

ROOT = os.path.dirname(os.path.abspath(__file__))
HOME = os.path.dirname(ROOT)
MODELS = os.path.join(HOME, "models")
SEGS = os.path.join(HOME, "long", "segs")
FRAMES = os.path.join(HOME, "long", "frames")
STATE_PATH = os.path.join(HOME, "long", "state.json")
CFG_PATH = os.path.join(HOME, "long", "config.json")
LOG_PATH = os.path.join(HOME, "long", "run.log")
FFMPEG_BIN = os.path.join(
    os.environ.get("LOCALAPPDATA", ""), "Microsoft", "WinGet", "Packages",
    "Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe", "ffmpeg-9.1-full_build", "bin",
)
for d in (SEGS, FRAMES, os.path.join(HOME, "long")):
    os.makedirs(d, exist_ok=True)

LOCK = threading.Lock()
STOP = threading.Event()
RUNNING = {"on": False, "thread": None, "msg": ""}


def tela_exe():
    for c in (os.path.join(HOME, "bin", "tela.exe"), os.path.join(HOME, "tela.exe")):
        if os.path.exists(c):
            return c
    return "tela.exe"


def ff(name):
    p = os.path.join(FFMPEG_BIN, name)
    return p if os.path.exists(p) else name


def image_size(path):
    """只读文件头拿宽高，支持 PNG / JPEG / GIF。"""
    try:
        with open(path, "rb") as f:
            b = f.read(64 * 1024)
    except OSError:
        return 0, 0
    if b[:8] == b"\x89PNG\r\n\x1a\n" and len(b) >= 24:
        return struct.unpack(">II", b[16:24])
    if b[:6] in (b"GIF87a", b"GIF89a") and len(b) >= 10:
        w, h = struct.unpack("<HH", b[6:10])
        return w, h
    if b[:2] == b"\xff\xd8":
        i = 2
        sof = (0xC0, 0xC1, 0xC2, 0xC3, 0xC5, 0xC6, 0xC7, 0xC9, 0xCA, 0xCB, 0xCD, 0xCE, 0xCF)
        while i < len(b) - 9:
            if b[i] != 0xFF:
                i += 1
                continue
            m = b[i + 1]
            if m in sof:
                h, w = struct.unpack(">HH", b[i + 5:i + 9])
                return w, h
            if m in (0xD8, 0xD9) or 0xD0 <= m <= 0xD7:
                i += 2
                continue
            i += 2 + struct.unpack(">H", b[i + 2:i + 4])[0]
    return 0, 0


def snap32(v):
    return max(32, int(round(v / 32.0)) * 32)


def fit_size(w, h, target_px):
    if not w or not h:
        return 0, 0
    r = w / h
    hh = (target_px / r) ** 0.5
    return snap32(hh * r), snap32(hh)


def log(msg):
    line = time.strftime("[%H:%M:%S] ") + msg
    try:
        with open(LOG_PATH, "a", encoding="utf-8") as f:
            f.write(line + "\n")
    except Exception:
        pass
    try:
        print(line, flush=True)
    except Exception:
        pass
    with LOCK:
        RUNNING["msg"] = msg


# ---------------- 子进程托管：主进程一死，子进程全跟着死 ----------------
def _make_job():
    """创建一个 KILL_ON_JOB_CLOSE 的 Job，主进程退出时连带杀掉所有子进程。"""
    try:
        import ctypes
        from ctypes import wintypes

        k32 = ctypes.WinDLL("kernel32", use_last_error=True)

        class IO_COUNTERS(ctypes.Structure):
            _fields_ = [("ReadOperationCount", ctypes.c_ulonglong),
                        ("WriteOperationCount", ctypes.c_ulonglong),
                        ("OtherOperationCount", ctypes.c_ulonglong),
                        ("ReadTransferCount", ctypes.c_ulonglong),
                        ("WriteTransferCount", ctypes.c_ulonglong),
                        ("OtherTransferCount", ctypes.c_ulonglong)]

        class BASIC(ctypes.Structure):
            _fields_ = [("PerProcessUserTimeLimit", ctypes.c_int64),
                        ("PerJobUserTimeLimit", ctypes.c_int64),
                        ("LimitFlags", wintypes.DWORD),
                        ("MinimumWorkingSetSize", ctypes.c_size_t),
                        ("MaximumWorkingSetSize", ctypes.c_size_t),
                        ("ActiveProcessLimit", wintypes.DWORD),
                        ("Affinity", ctypes.c_size_t),
                        ("PriorityClass", wintypes.DWORD),
                        ("SchedulingClass", wintypes.DWORD)]

        class EXT(ctypes.Structure):
            _fields_ = [("BasicLimitInformation", BASIC),
                        ("IoInfo", IO_COUNTERS),
                        ("ProcessMemoryLimit", ctypes.c_size_t),
                        ("JobMemoryLimit", ctypes.c_size_t),
                        ("PeakProcessMemoryUsed", ctypes.c_size_t),
                        ("PeakJobMemoryUsed", ctypes.c_size_t)]

        job = k32.CreateJobObjectW(None, None)
        if not job:
            return None, None
        info = EXT()
        info.BasicLimitInformation.LimitFlags = 0x2000  # KILL_ON_JOB_CLOSE
        k32.SetInformationJobObject(job, 9, ctypes.byref(info), ctypes.sizeof(info))
        return job, k32
    except Exception as e:
        print("job init failed:", e)
        return None, None


JOB, K32 = _make_job()


def adopt(pid):
    """把子进程拉进 Job，父进程死了它活不了。"""
    if not JOB or not K32:
        return
    try:
        h = K32.OpenProcess(0x1F0FFF, False, pid)
        if h:
            K32.AssignProcessToJobObject(JOB, h)
            K32.CloseHandle(h)
    except Exception:
        pass


def load_state():
    if os.path.exists(STATE_PATH):
        try:
            return json.load(open(STATE_PATH, encoding="utf-8"))
        except Exception:
            pass
    return {}


def save_state(st):
    tmp = STATE_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(st, f, ensure_ascii=False, indent=1)
    os.replace(tmp, STATE_PATH)


def env():
    e = os.environ.copy()
    e["TELA_MODELS"] = MODELS
    if os.path.isdir(FFMPEG_BIN):
        e["PATH"] = FFMPEG_BIN + os.pathsep + e.get("PATH", "")
    e["PYTHONIOENCODING"] = "utf-8"
    return e


# ---------------- 常驻服务（省掉每段重复加载 20GB 权重） ----------------
SERVER = {"proc": None, "key": None}
SERVE_PORT = 8770


def _healthy():
    try:
        with urllib.request.urlopen("http://127.0.0.1:%d/health" % SERVE_PORT, timeout=3) as r:
            d = json.loads(r.read().decode())
            return bool(d.get("ready")) and d.get("status") == "ok"
    except Exception:
        return False


def stop_server():
    p = SERVER.get("proc")
    if p and p.poll() is None:
        try:
            p.kill()
        except Exception:
            pass
    SERVER["proc"] = None
    SERVER["key"] = None


def ensure_server(cfg):
    key = json.dumps([cfg.get("checkpoint"), cfg.get("lora_file"), cfg.get("speed"),
                      cfg.get("vram")], sort_keys=True)
    if SERVER["proc"] and SERVER["proc"].poll() is None and SERVER["key"] == key:
        return True
    stop_server()
    time.sleep(1)
    cmd = [tela_exe(), "serve",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]
    if cfg.get("lora_file") and str(cfg.get("speed")) in ("4", "8"):
        cmd += ["--lora", cfg["lora_file"] + ":1.0"]
    cmd += ["--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--listen", "127.0.0.1:%d" % SERVE_PORT]
    log("启动常驻服务（只加载一次，后续每段复用，约 30 秒）…")
    try:
        # 不隐藏窗口、不吞输出：tela serve 的日志直接打在 cmd 里
        p = subprocess.Popen(cmd, stdout=None, stderr=None, env=env(), cwd=HOME)
        adopt(p.pid)
    except Exception as e:
        log("常驻服务启动异常: %s" % e)
        return False
    t0 = time.time()
    while time.time() - t0 < 180:
        time.sleep(2)
        if _healthy():
            SERVER["proc"] = p
            SERVER["key"] = key
            log("常驻服务就绪，用时 %.0f 秒" % (time.time() - t0))
            return True
        if p.poll() is not None:
            log("常驻服务退出了，改用命令行模式")
            return False
    try:
        p.kill()
    except Exception:
        pass
    log("常驻服务超时，改用命令行模式")
    return False


def strip_audio(path):
    """0.5.x 的 serve 会带音轨，这里用流拷贝快速剥掉（不重新编码）。"""
    tmp = path + ".na.mp4"
    try:
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-i", path,
                        "-c", "copy", "-an", tmp],
                       capture_output=True, timeout=180,
                       creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
        if os.path.exists(tmp) and os.path.getsize(tmp) > 10000:
            os.remove(path)
            os.replace(tmp, path)
    except Exception:
        if os.path.exists(tmp):
            try:
                os.remove(tmp)
            except OSError:
                pass


def run_segment_serve(cfg, idx, first, out_path, prompt):
    w, h = int(cfg["width"]), int(cfg["height"])
    frames = int(cfg.get("frames") or 209)
    seed = int(cfg.get("seed") or 1000) + idx
    body = {"prompt": prompt, "frames": frames, "seed": seed,
            "size": "%dx%d" % (w, h), "audio": "none"}
    if first:
        body["first_frame"] = first
    try:
        req = urllib.request.Request("http://127.0.0.1:%d/v1/videos" % SERVE_PORT,
                                     data=json.dumps(body).encode(),
                                     headers={"Content-Type": "application/json"})
        with urllib.request.urlopen(req, timeout=60) as r:
            job = json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        log("提交失败 %s: %s" % (e.code, e.read().decode("utf-8", "replace")[:200]))
        return False
    except Exception as e:
        log("提交异常: %s" % e)
        return False

    vid = job.get("id")
    if not vid:
        log("服务没给任务 id: %s" % str(job)[:160])
        return False

    t0 = time.time()
    while time.time() - t0 < 3600:
        if STOP.is_set():
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return False
        time.sleep(3)
        try:
            with urllib.request.urlopen("http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid),
                                        timeout=10) as r:
                j = json.loads(r.read().decode())
        except Exception:
            continue
        st = j.get("status")
        RUNNING["msg"] = "第 %d 段渲染中 %s%%（常驻模式）" % (idx, j.get("progress") or 0)
        if st == "completed":
            try:
                with urllib.request.urlopen(
                        "http://127.0.0.1:%d/v1/videos/%s/content" % (SERVE_PORT, vid), timeout=600) as r:
                    data = r.read()
                with open(out_path, "wb") as f:
                    f.write(data)
                if cfg.get("strip_audio", True):
                    strip_audio(out_path)
            except Exception as e:
                log("取回视频失败: %s" % e)
                return False
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return os.path.exists(out_path) and os.path.getsize(out_path) > 20000
        if st == "failed":
            log("服务返回失败: %s" % str(j.get("error"))[:200])
            return False
    return False


def prepare_prompt(cfg):
    prompt = (cfg.get("prompt") or "").strip()
    if "non_diegetic_music" not in prompt.lower():
        prompt += ("\n\noverall_soundscape: Natural ambience that matches the scene. "
                   "No background music.\nnon_diegetic_music: N/A")
    return prompt


def build_cmd(cfg, idx, first_frame, out_path):
    w, h = int(cfg["width"]), int(cfg["height"])
    frames = int(cfg.get("frames") or 209)
    seed = int(cfg.get("seed") or 1000) + idx
    prompt = prepare_prompt(cfg)

    cmd = [tela_exe(), "render",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]

    speed = str(cfg.get("speed") or "4")
    lora = cfg.get("lora_file") or ""
    if speed == "4" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0",
                "--shift", "6/3", "--steps", "4"]
    elif speed == "8" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0", "--shift", "6/3",
                "--knots", "1.0,0.976744,0.947368,0.909091,0.857143,0.782609,0.666667,0.461538,0.0"]
    else:
        cmd += ["--lora", "none", "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3",
                "--steps", str(cfg.get("steps") or 25)]

    if first_frame:
        cmd += ["--first-frame", first_frame]
    cmd += ["--size", f"{w}x{h}", "--frames", str(frames), "--seed", str(seed)]
    cmd += ["--audio", "none", "--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--prompt", prompt, "-o", out_path]
    return cmd


def run_cmd(cmd, timeout=3600):
    p = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                         env=env(), cwd=HOME, bufsize=0,
                         creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    adopt(p.pid)
    tail = []
    for raw in iter(p.stdout.readline, b""):
        line = raw.decode("utf-8", "replace").rstrip()
        if line:
            tail.append(line)
            tail = tail[-40:]
            if "render ·" in line or "[tela:perf" in line or "error" in line.lower():
                log("   " + line[:180])
    p.wait()
    return p.returncode, tail


def grab_frame(mp4, out_png, last=True):
    """从视频里抽最后一帧（或第一帧）"""
    tmp = out_png.replace(".png", "_tmp.png")
    if os.path.exists(tmp):
        os.remove(tmp)
    vf = "select=eq(n\\,%s)" % ("99999" if last else "0")
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y"]
    if last:
        cmd += ["-sseof", "-0.4"]
    cmd += ["-i", mp4, "-update", "1", "-vframes", "1", "-q:v", "2", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-i", mp4,
           "-vf", vf, "-vframes", "1", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    return False


def loop(cfg):
    total = int(cfg["total_segments"])
    anchor_every = int(cfg.get("anchor_every") or 0)
    st = load_state()
    key = json.dumps({k: cfg.get(k) for k in
                      ("width", "height", "frames", "total_segments", "prompt",
                       "speed", "anchor_every", "first_image", "checkpoint", "lora_file")},
                     sort_keys=True)
    if st.get("key") != key:
        # 配置变了：旧分段不能复用，归档后重头来
        if os.path.isdir(SEGS) and os.listdir(SEGS):
            arch = SEGS + "_" + time.strftime("%m%d_%H%M%S")
            try:
                os.replace(SEGS, arch)
                os.makedirs(SEGS, exist_ok=True)
                log("配置有变化，旧分段已归档到 " + os.path.basename(arch))
            except OSError as e:
                log("归档旧分段失败: %s" % e)
        st = {"key": key}
    st["cfg"] = cfg
    st.setdefault("done", 0)
    st.setdefault("started", time.time())
    st.setdefault("seg_seconds", [])
    save_state(st)

    log(f"开始：目标 {total} 段，已完成 {st['done']} 段")
    last_png = os.path.join(FRAMES, "last.png")
    anchor_png = os.path.join(FRAMES, "anchor.png")

    while st["done"] < total:
        if STOP.is_set():
            log("收到暂停指令，停在 %d/%d 段，状态已保存" % (st["done"], total))
            break
        idx = st["done"] + 1
        seg_path = os.path.join(SEGS, "seg_%04d.mp4" % idx)

        if os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
            log(f"第 {idx} 段已存在，跳过")
            st["done"] = idx
            save_state(st)
            continue

        first = None
        if idx == 1:
            fi = cfg.get("first_image") or ""
            if fi and os.path.exists(fi):
                first = fi
                log("第 1 段：用你给的起始图起头")
            else:
                log("第 1 段：纯文字起头")
        elif anchor_every and idx > 1 and (idx - 1) % anchor_every == 0 and os.path.exists(anchor_png):
            first = anchor_png
            log(f"第 {idx} 段：回到锚点重新起头（压漂移）")
        elif os.path.exists(last_png):
            first = last_png
        else:
            log(f"第 {idx} 段：找不到上一段末帧，退回文生")
        if first is None and idx > 1:
            log(f"第 {idx} 段：缺少接续帧，仍按文生继续")

        cmd = build_cmd(cfg, idx, first, seg_path)
        t0 = time.time()
        ok = False

        # 优先走常驻服务（省掉每段重复加载），失败自动回落命令行
        if cfg.get("use_serve", True) and ensure_server(cfg):
            ok = run_segment_serve(cfg, idx, first, seg_path, prepare_prompt(cfg))
            if not ok:
                log("常驻模式这段没成，换命令行重试")

        if not ok:
            for attempt in range(1, 4):
                code, tail = run_cmd(cmd)
                if code == 0 and os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
                    ok = True
                    break
                log(f"第 {idx} 段第 {attempt} 次失败（code={code}），重试")
                if STOP.is_set():
                    break
                time.sleep(5)
        if not ok:
            log(f"第 {idx} 段连续失败，暂停。修好后重新启动会从这里继续")
            st["paused_at"] = idx
            save_state(st)
            break

        dt = time.time() - t0
        st["seg_seconds"].append(round(dt, 1))
        frame_ok = grab_frame(seg_path, last_png, last=True)
        if frame_ok:
            try:
                shutil.copyfile(last_png, os.path.join(FRAMES, "s_%04d.png" % idx))
            except OSError:
                pass
        if idx == 1 and frame_ok:
            grab_frame(seg_path, anchor_png, last=False)
        st["done"] = idx
        st["last_frame"] = last_png
        save_state(st)

        avg = sum(st["seg_seconds"]) / len(st["seg_seconds"])
        eta = avg * (total - idx) / 3600
        log(f"第 {idx}/{total} 段完成 {dt:.0f}s，平均 {avg:.0f}s/段，预计还要 {eta:.1f} 小时")

    if st["done"] >= total:
        log("全部段完成，开始拼接")
        merge(cfg, st)
        st["merged"] = True
        save_state(st)
    stop_server()
    RUNNING["on"] = False


def merge(cfg, st):
    total = st["done"]
    lst = os.path.join(HOME, "long", "concat.txt")
    with open(lst, "w", encoding="utf-8") as f:
        for i in range(1, total + 1):
            p = os.path.join(SEGS, "seg_%04d.mp4" % i).replace("\\", "/")
            f.write("file '%s'\n" % p)
    out = os.path.join(HOME, "long", "long_final.mp4")
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-f", "concat", "-safe", "0",
           "-i", lst, "-c:v", "copy", "-an", out]
    subprocess.run(cmd, capture_output=True, timeout=1800,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(out):
        log(f"拼接完成: {out} ({os.path.getsize(out)/1e6:.0f} MB)")
    else:
        log("拼接失败，分段文件都在 long/segs 里")


def start_job(cfg):
    if RUNNING["on"]:
        return False
    STOP.clear()
    RUNNING["on"] = True
    RUNNING["msg"] = "启动中"
    t = threading.Thread(target=loop, args=(cfg,), daemon=True)
    t.start()
    RUNNING["thread"] = t
    return True


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        u = urlparse(self.path)
        q = parse_qs(u.query)
        if u.path in ("/", "/index.html"):
            with open(os.path.join(ROOT, "longjob.html"), "rb") as f:
                return self._send(200, f.read(), "text/html; charset=utf-8")
        if u.path == "/api/models":
            out = {"checkpoints": [], "loras": []}
            for sub, key in (("diffusion_models", "checkpoints"), ("loras", "loras")):
                p = os.path.join(MODELS, sub)
                if os.path.isdir(p):
                    out[key] = sorted(f for f in os.listdir(p) if f.endswith(".safetensors"))
            return self._send(200, json.dumps(out, ensure_ascii=False))
        if u.path == "/api/status":
            st = load_state()
            segs = sorted([f for f in os.listdir(SEGS) if f.endswith(".mp4")])
            cfg = st.get("cfg", {})
            total = int(cfg.get("total_segments") or 0)
            done = st.get("done", 0)
            secs = st.get("seg_seconds") or []
            avg = (sum(secs) / len(secs)) if secs else 0
            return self._send(200, json.dumps({
                "running": RUNNING["on"],
                "msg": RUNNING["msg"],
                "done": done, "total": total,
                "avg": round(avg, 1),
                "eta_hours": round(avg * max(total - done, 0) / 3600, 2),
                "elapsed_hours": round((time.time() - st.get("started", time.time())) / 3600, 2),
                "segs": segs[-12:],
                "merged": st.get("merged", False),
                "last_frame": os.path.exists(os.path.join(FRAMES, "last.png")),
            }, ensure_ascii=False))
        if u.path.startswith("/segs/"):
            p = os.path.join(SEGS, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        if u.path.startswith("/frames/"):
            p = os.path.join(FRAMES, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "image/png")
        if u.path == "/long_final.mp4":
            p = os.path.join(HOME, "long", "long_final.mp4")
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        return self._send(404, "not found", "text/plain")

    def do_POST(self):
        u = urlparse(self.path)
        n = int(self.headers.get("Content-Length") or 0)
        try:
            data = json.loads(self.rfile.read(n).decode("utf-8")) if n else {}
        except Exception:
            data = {}
        if u.path == "/api/upload":
            b64 = data.get("data", "")
            if "," in b64:
                b64 = b64.split(",", 1)[1]
            ext = data.get("ext") or ".png"
            upd = os.path.join(HOME, "long", "uploads")
            os.makedirs(upd, exist_ok=True)
            path = os.path.join(upd, "%d_%s%s" % (int(time.time()), uuid.uuid4().hex[:6], ext))
            with open(path, "wb") as f:
                f.write(base64.b64decode(b64))
            w, h = image_size(path)
            fw, fh = fit_size(w, h, int(data.get("px") or 520000))
            return self._send(200, json.dumps({"path": path, "w": w, "h": h, "fit_w": fw, "fit_h": fh},
                                              ensure_ascii=False))
        if u.path == "/api/start":
            try:
                cfg = data["config"]
                cfg["total_segments"] = int(cfg["total_segments"])
            except Exception as e:
                return self._send(400, json.dumps({"error": str(e)}))
            with open(CFG_PATH, "w", encoding="utf-8") as f:
                json.dump(cfg, f, ensure_ascii=False, indent=1)
            ok = start_job(cfg)
            return self._send(200, json.dumps({"ok": ok}))
        if u.path == "/api/pause":
            STOP.set()
            return self._send(200, json.dumps({"ok": True}))
        return self._send(404, "not found", "text/plain")


if __name__ == "__main__":
    import atexit
    import webbrowser
    atexit.register(stop_server)
    port = int(os.environ.get("TELA_LONG_PORT", "7862"))
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", port), Handler)
    except OSError:
        print("port busy, opening page")
        webbrowser.open(f"http://127.0.0.1:{port}")
        raise SystemExit(0)
    print("=" * 58)
    print(f"  tela 长视频控制台: http://127.0.0.1:{port}")
    print("  关闭这个窗口 = 停止服务 + 释放显存（子进程一并退出）")
    print("=" * 58, flush=True)
    if os.environ.get("TELA_UI_NO_BROWSER") != "1":
        threading.Timer(1.2, lambda: webbrowser.open(f"http://127.0.0.1:{port}")).start()
    try:
        srv.serve_forever()
    finally:
        stop_server()
        print("已退出，显存已释放。", flush=True)
````

---

### `ui/windowjob.py`

- 文件路径：`D:\aipower\tela\ui/windowjob.py`
- 文件大小：27675 bytes
- 总行数：713
- SHA-256：`54592d4fc2ca13eaeafa30b225292030726dfad50b18ec285b8997f7fbdfab24`
- 是否完整：是（完整文件内容，原始顺序）

````python
"""tela 长视频链式生成器 —— 独立进程，端口 7862，完全不碰原来的控制台。

原理：每一段生成完成后抽出最后一帧，作为下一段的首帧，一段接一段串起来。
状态写进 state.json，中途断了重开还能接着跑。
"""
import base64
import json
import os
import shutil
import struct
import subprocess
import threading
import time
import urllib.error
import urllib.request
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

ROOT = os.path.dirname(os.path.abspath(__file__))
HOME = os.path.dirname(ROOT)
MODELS = os.path.join(HOME, "models")
SEGS = os.path.join(HOME, "long2", "segs")
FRAMES = os.path.join(HOME, "long2", "frames")
STATE_PATH = os.path.join(HOME, "long2", "state.json")
CFG_PATH = os.path.join(HOME, "long2", "config.json")
LOG_PATH = os.path.join(HOME, "long2", "run.log")
FFMPEG_BIN = os.path.join(
    os.environ.get("LOCALAPPDATA", ""), "Microsoft", "WinGet", "Packages",
    "Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe", "ffmpeg-9.1-full_build", "bin",
)
for d in (SEGS, FRAMES, os.path.join(HOME, "long2")):
    os.makedirs(d, exist_ok=True)

LOCK = threading.Lock()
STOP = threading.Event()
RUNNING = {"on": False, "thread": None, "msg": ""}


def tela_exe():
    for c in (os.path.join(HOME, "bin", "tela.exe"), os.path.join(HOME, "tela.exe")):
        if os.path.exists(c):
            return c
    return "tela.exe"


def ff(name):
    p = os.path.join(FFMPEG_BIN, name)
    return p if os.path.exists(p) else name


def image_size(path):
    """只读文件头拿宽高，支持 PNG / JPEG / GIF。"""
    try:
        with open(path, "rb") as f:
            b = f.read(64 * 1024)
    except OSError:
        return 0, 0
    if b[:8] == b"\x89PNG\r\n\x1a\n" and len(b) >= 24:
        return struct.unpack(">II", b[16:24])
    if b[:6] in (b"GIF87a", b"GIF89a") and len(b) >= 10:
        w, h = struct.unpack("<HH", b[6:10])
        return w, h
    if b[:2] == b"\xff\xd8":
        i = 2
        sof = (0xC0, 0xC1, 0xC2, 0xC3, 0xC5, 0xC6, 0xC7, 0xC9, 0xCA, 0xCB, 0xCD, 0xCE, 0xCF)
        while i < len(b) - 9:
            if b[i] != 0xFF:
                i += 1
                continue
            m = b[i + 1]
            if m in sof:
                h, w = struct.unpack(">HH", b[i + 5:i + 9])
                return w, h
            if m in (0xD8, 0xD9) or 0xD0 <= m <= 0xD7:
                i += 2
                continue
            i += 2 + struct.unpack(">H", b[i + 2:i + 4])[0]
    return 0, 0


def snap32(v):
    return max(32, int(round(v / 32.0)) * 32)


def fit_size(w, h, target_px):
    if not w or not h:
        return 0, 0
    r = w / h
    hh = (target_px / r) ** 0.5
    return snap32(hh * r), snap32(hh)


def log(msg):
    line = time.strftime("[%H:%M:%S] ") + msg
    try:
        with open(LOG_PATH, "a", encoding="utf-8") as f:
            f.write(line + "\n")
    except Exception:
        pass
    try:
        print(line, flush=True)
    except Exception:
        pass
    with LOCK:
        RUNNING["msg"] = msg


# ---------------- 子进程托管：主进程一死，子进程全跟着死 ----------------
def _make_job():
    """创建一个 KILL_ON_JOB_CLOSE 的 Job，主进程退出时连带杀掉所有子进程。"""
    try:
        import ctypes
        from ctypes import wintypes

        k32 = ctypes.WinDLL("kernel32", use_last_error=True)

        class IO_COUNTERS(ctypes.Structure):
            _fields_ = [("ReadOperationCount", ctypes.c_ulonglong),
                        ("WriteOperationCount", ctypes.c_ulonglong),
                        ("OtherOperationCount", ctypes.c_ulonglong),
                        ("ReadTransferCount", ctypes.c_ulonglong),
                        ("WriteTransferCount", ctypes.c_ulonglong),
                        ("OtherTransferCount", ctypes.c_ulonglong)]

        class BASIC(ctypes.Structure):
            _fields_ = [("PerProcessUserTimeLimit", ctypes.c_int64),
                        ("PerJobUserTimeLimit", ctypes.c_int64),
                        ("LimitFlags", wintypes.DWORD),
                        ("MinimumWorkingSetSize", ctypes.c_size_t),
                        ("MaximumWorkingSetSize", ctypes.c_size_t),
                        ("ActiveProcessLimit", wintypes.DWORD),
                        ("Affinity", ctypes.c_size_t),
                        ("PriorityClass", wintypes.DWORD),
                        ("SchedulingClass", wintypes.DWORD)]

        class EXT(ctypes.Structure):
            _fields_ = [("BasicLimitInformation", BASIC),
                        ("IoInfo", IO_COUNTERS),
                        ("ProcessMemoryLimit", ctypes.c_size_t),
                        ("JobMemoryLimit", ctypes.c_size_t),
                        ("PeakProcessMemoryUsed", ctypes.c_size_t),
                        ("PeakJobMemoryUsed", ctypes.c_size_t)]

        job = k32.CreateJobObjectW(None, None)
        if not job:
            return None, None
        info = EXT()
        info.BasicLimitInformation.LimitFlags = 0x2000  # KILL_ON_JOB_CLOSE
        k32.SetInformationJobObject(job, 9, ctypes.byref(info), ctypes.sizeof(info))
        return job, k32
    except Exception as e:
        print("job init failed:", e)
        return None, None


JOB, K32 = _make_job()


def adopt(pid):
    """把子进程拉进 Job，父进程死了它活不了。"""
    if not JOB or not K32:
        return
    try:
        h = K32.OpenProcess(0x1F0FFF, False, pid)
        if h:
            K32.AssignProcessToJobObject(JOB, h)
            K32.CloseHandle(h)
    except Exception:
        pass


def load_state():
    if os.path.exists(STATE_PATH):
        try:
            return json.load(open(STATE_PATH, encoding="utf-8"))
        except Exception:
            pass
    return {}


def save_state(st):
    tmp = STATE_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(st, f, ensure_ascii=False, indent=1)
    os.replace(tmp, STATE_PATH)


def env():
    e = os.environ.copy()
    e["TELA_MODELS"] = MODELS
    if os.path.isdir(FFMPEG_BIN):
        e["PATH"] = FFMPEG_BIN + os.pathsep + e.get("PATH", "")
    e["PYTHONIOENCODING"] = "utf-8"
    return e


# ---------------- 常驻服务（省掉每段重复加载 20GB 权重） ----------------
SERVER = {"proc": None, "key": None}
SERVE_PORT = 8770


def _healthy():
    try:
        with urllib.request.urlopen("http://127.0.0.1:%d/health" % SERVE_PORT, timeout=3) as r:
            d = json.loads(r.read().decode())
            return bool(d.get("ready")) and d.get("status") == "ok"
    except Exception:
        return False


def stop_server():
    p = SERVER.get("proc")
    if p and p.poll() is None:
        try:
            p.kill()
        except Exception:
            pass
    SERVER["proc"] = None
    SERVER["key"] = None


def ensure_server(cfg):
    key = json.dumps([cfg.get("checkpoint"), cfg.get("lora_file"), cfg.get("speed"),
                      cfg.get("vram")], sort_keys=True)
    if SERVER["proc"] and SERVER["proc"].poll() is None and SERVER["key"] == key:
        return True
    stop_server()
    time.sleep(1)
    cmd = [tela_exe(), "serve",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]
    if cfg.get("lora_file") and str(cfg.get("speed")) in ("4", "8"):
        cmd += ["--lora", cfg["lora_file"] + ":1.0"]
    cmd += ["--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--listen", "127.0.0.1:%d" % SERVE_PORT]
    log("启动常驻服务（只加载一次，后续每段复用，约 30 秒）…")
    try:
        # 不隐藏窗口、不吞输出：tela serve 的日志直接打在 cmd 里
        p = subprocess.Popen(cmd, stdout=None, stderr=None, env=env(), cwd=HOME)
        adopt(p.pid)
    except Exception as e:
        log("常驻服务启动异常: %s" % e)
        return False
    t0 = time.time()
    while time.time() - t0 < 180:
        time.sleep(2)
        if _healthy():
            SERVER["proc"] = p
            SERVER["key"] = key
            log("常驻服务就绪，用时 %.0f 秒" % (time.time() - t0))
            return True
        if p.poll() is not None:
            log("常驻服务退出了，改用命令行模式")
            return False
    try:
        p.kill()
    except Exception:
        pass
    log("常驻服务超时，改用命令行模式")
    return False


def strip_audio(path):
    """0.5.x 的 serve 会带音轨，这里用流拷贝快速剥掉（不重新编码）。"""
    tmp = path + ".na.mp4"
    try:
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-i", path,
                        "-c", "copy", "-an", tmp],
                       capture_output=True, timeout=180,
                       creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
        if os.path.exists(tmp) and os.path.getsize(tmp) > 10000:
            os.remove(path)
            os.replace(tmp, path)
    except Exception:
        if os.path.exists(tmp):
            try:
                os.remove(tmp)
            except OSError:
                pass


def run_segment_serve(cfg, idx, first, out_path, prompt):
    w, h = int(cfg["width"]), int(cfg["height"])
    frames = int(cfg.get("frames") or 209)
    seed = int(cfg.get("seed") or 1000) + idx
    body = {"prompt": prompt, "frames": frames, "seed": seed,
            "size": "%dx%d" % (w, h), "audio": "none"}
    if first:
        body["first_frame"] = first
    try:
        req = urllib.request.Request("http://127.0.0.1:%d/v1/videos" % SERVE_PORT,
                                     data=json.dumps(body).encode(),
                                     headers={"Content-Type": "application/json"})
        with urllib.request.urlopen(req, timeout=60) as r:
            job = json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        log("提交失败 %s: %s" % (e.code, e.read().decode("utf-8", "replace")[:200]))
        return False
    except Exception as e:
        log("提交异常: %s" % e)
        return False

    vid = job.get("id")
    if not vid:
        log("服务没给任务 id: %s" % str(job)[:160])
        return False

    t0 = time.time()
    while time.time() - t0 < 3600:
        if STOP.is_set():
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return False
        time.sleep(3)
        try:
            with urllib.request.urlopen("http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid),
                                        timeout=10) as r:
                j = json.loads(r.read().decode())
        except Exception:
            continue
        st = j.get("status")
        RUNNING["msg"] = "第 %d 段渲染中 %s%%（常驻模式）" % (idx, j.get("progress") or 0)
        if st == "completed":
            try:
                with urllib.request.urlopen(
                        "http://127.0.0.1:%d/v1/videos/%s/content" % (SERVE_PORT, vid), timeout=600) as r:
                    data = r.read()
                with open(out_path, "wb") as f:
                    f.write(data)
                if cfg.get("strip_audio", True):
                    strip_audio(out_path)
            except Exception as e:
                log("取回视频失败: %s" % e)
                return False
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return os.path.exists(out_path) and os.path.getsize(out_path) > 20000
        if st == "failed":
            log("服务返回失败: %s" % str(j.get("error"))[:200])
            return False
    return False


def prepare_prompt(cfg):
    prompt = (cfg.get("prompt") or "").strip()
    if "non_diegetic_music" not in prompt.lower():
        prompt += ("\n\noverall_soundscape: Natural ambience that matches the scene. "
                   "No background music.\nnon_diegetic_music: N/A")
    return prompt


def frames_for(seconds):
    """秒数 -> 17k+5 帧数（30s = 719 帧，60s = 1433 帧）"""
    total = int(round(float(seconds) * 24))
    k = max(1, int((total - 5) // 17))
    return 17 * k + 5


def build_cmd(cfg, idx, first_frame, out_path):
    w, h = int(cfg["width"]), int(cfg["height"])
    seg_sec = float(cfg.get("seg_seconds") or 30)
    frames = frames_for(seg_sec)
    seed = int(cfg.get("seed") or 1000) + idx
    prompt = prepare_prompt(cfg)

    cmd = [tela_exe(), "render",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]

    speed = str(cfg.get("speed") or "4")
    lora = cfg.get("lora_file") or ""
    if speed == "4" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0",
                "--shift", "6/3", "--steps", "4"]
    elif speed == "8" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0", "--shift", "6/3",
                "--knots", "1.0,0.976744,0.947368,0.909091,0.857143,0.782609,0.666667,0.461538,0.0"]
    else:
        cmd += ["--lora", "none", "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3",
                "--steps", str(cfg.get("steps") or 25)]

    if first_frame:
        cmd += ["--first-frame", first_frame]
    cmd += ["--size", f"{w}x{h}", "--frames", str(frames), "--seed", str(seed)]
    win = int(cfg.get("window_frames") or 141)
    ov = int(cfg.get("window_overlap") or 39)
    if frames > win:
        cmd += ["--window-frames", str(win), "--window-overlap", str(ov)]
        cmd += ["--window-blend", str(cfg.get("window_blend") or "warmup:4:5")]
    cmd += ["--audio", "none", "--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--prompt", prompt, "-o", out_path]
    return cmd


def run_cmd(cmd, timeout=3600):
    p = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                         env=env(), cwd=HOME, bufsize=0,
                         creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    adopt(p.pid)
    tail = []
    for raw in iter(p.stdout.readline, b""):
        line = raw.decode("utf-8", "replace").rstrip()
        if line:
            tail.append(line)
            tail = tail[-40:]
            if "render ·" in line or "[tela:perf" in line or "error" in line.lower():
                log("   " + line[:180])
    p.wait()
    return p.returncode, tail


def grab_frame(mp4, out_png, last=True):
    """从视频里抽最后一帧（或第一帧）"""
    tmp = out_png.replace(".png", "_tmp.png")
    if os.path.exists(tmp):
        os.remove(tmp)
    vf = "select=eq(n\\,%s)" % ("99999" if last else "0")
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y"]
    if last:
        cmd += ["-sseof", "-0.4"]
    cmd += ["-i", mp4, "-update", "1", "-vframes", "1", "-q:v", "2", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-i", mp4,
           "-vf", vf, "-vframes", "1", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    return False


def loop(cfg):
    total = int(cfg["total_segments"])
    anchor_every = int(cfg.get("anchor_every") or 0)
    st = load_state()
    key = json.dumps({k: cfg.get(k) for k in
                      ("width", "height", "frames", "total_segments", "prompt",
                       "speed", "anchor_every", "first_image", "checkpoint", "lora_file")},
                     sort_keys=True)
    if st.get("key") != key:
        # 配置变了：旧分段不能复用，归档后重头来
        if os.path.isdir(SEGS) and os.listdir(SEGS):
            arch = SEGS + "_" + time.strftime("%m%d_%H%M%S")
            try:
                os.replace(SEGS, arch)
                os.makedirs(SEGS, exist_ok=True)
                log("配置有变化，旧分段已归档到 " + os.path.basename(arch))
            except OSError as e:
                log("归档旧分段失败: %s" % e)
        st = {"key": key}
    st["cfg"] = cfg
    st.setdefault("done", 0)
    st.setdefault("started", time.time())
    st.setdefault("seg_seconds", [])
    save_state(st)

    log(f"开始：目标 {total} 段，已完成 {st['done']} 段")
    last_png = os.path.join(FRAMES, "last.png")
    anchor_png = os.path.join(FRAMES, "anchor.png")

    while st["done"] < total:
        if STOP.is_set():
            log("收到暂停指令，停在 %d/%d 段，状态已保存" % (st["done"], total))
            break
        idx = st["done"] + 1
        seg_path = os.path.join(SEGS, "seg_%04d.mp4" % idx)

        if os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
            log(f"第 {idx} 段已存在，跳过")
            st["done"] = idx
            save_state(st)
            continue

        first = None
        if idx == 1:
            fi = cfg.get("first_image") or ""
            if fi and os.path.exists(fi):
                first = fi
                log("第 1 段：用你给的起始图起头")
            else:
                log("第 1 段：纯文字起头")
        elif anchor_every and idx > 1 and (idx - 1) % anchor_every == 0 and os.path.exists(anchor_png):
            first = anchor_png
            log(f"第 {idx} 段：回到锚点重新起头（压漂移）")
        elif os.path.exists(last_png):
            first = last_png
        else:
            log(f"第 {idx} 段：找不到上一段末帧，退回文生")
        if first is None and idx > 1:
            log(f"第 {idx} 段：缺少接续帧，仍按文生继续")

        cmd = build_cmd(cfg, idx, first, seg_path)
        t0 = time.time()
        ok = False

        # 优先走常驻服务（省掉每段重复加载），失败自动回落命令行
        if cfg.get("use_serve", False) and ensure_server(cfg):
            ok = run_segment_serve(cfg, idx, first, seg_path, prepare_prompt(cfg))
            if not ok:
                log("常驻模式这段没成，换命令行重试")

        if not ok:
            for attempt in range(1, 4):
                code, tail = run_cmd(cmd)
                if code == 0 and os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
                    ok = True
                    break
                log(f"第 {idx} 段第 {attempt} 次失败（code={code}），重试")
                if STOP.is_set():
                    break
                time.sleep(5)
        if not ok:
            log(f"第 {idx} 段连续失败，暂停。修好后重新启动会从这里继续")
            st["paused_at"] = idx
            save_state(st)
            break

        dt = time.time() - t0
        st["seg_seconds"].append(round(dt, 1))
        frame_ok = grab_frame(seg_path, last_png, last=True)
        if frame_ok:
            try:
                shutil.copyfile(last_png, os.path.join(FRAMES, "s_%04d.png" % idx))
            except OSError:
                pass
        if idx == 1 and frame_ok:
            grab_frame(seg_path, anchor_png, last=False)
        st["done"] = idx
        st["last_frame"] = last_png
        save_state(st)

        avg = sum(st["seg_seconds"]) / len(st["seg_seconds"])
        eta = avg * (total - idx) / 3600
        log(f"第 {idx}/{total} 段完成 {dt:.0f}s，平均 {avg:.0f}s/段，预计还要 {eta:.1f} 小时")

    if st["done"] >= total:
        log("全部段完成，开始拼接")
        merge(cfg, st)
        st["merged"] = True
        save_state(st)
    stop_server()
    RUNNING["on"] = False


def merge(cfg, st):
    total = st["done"]
    lst = os.path.join(HOME, "long2", "concat.txt")
    with open(lst, "w", encoding="utf-8") as f:
        for i in range(1, total + 1):
            p = os.path.join(SEGS, "seg_%04d.mp4" % i).replace("\\", "/")
            f.write("file '%s'\n" % p)
    out = os.path.join(HOME, "long2", "long_final.mp4")
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-f", "concat", "-safe", "0",
           "-i", lst, "-c:v", "copy", "-an", out]
    subprocess.run(cmd, capture_output=True, timeout=1800,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(out):
        log(f"拼接完成: {out} ({os.path.getsize(out)/1e6:.0f} MB)")
    else:
        log("拼接失败，分段文件都在 long/segs 里")


def start_job(cfg):
    if RUNNING["on"]:
        return False
    STOP.clear()
    RUNNING["on"] = True
    RUNNING["msg"] = "启动中"
    t = threading.Thread(target=loop, args=(cfg,), daemon=True)
    t.start()
    RUNNING["thread"] = t
    return True


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        u = urlparse(self.path)
        q = parse_qs(u.query)
        if u.path in ("/", "/index.html"):
            with open(os.path.join(ROOT, "windowjob.html"), "rb") as f:
                return self._send(200, f.read(), "text/html; charset=utf-8")
        if u.path == "/api/models":
            out = {"checkpoints": [], "loras": []}
            for sub, key in (("diffusion_models", "checkpoints"), ("loras", "loras")):
                p = os.path.join(MODELS, sub)
                if os.path.isdir(p):
                    out[key] = sorted(f for f in os.listdir(p) if f.endswith(".safetensors"))
            return self._send(200, json.dumps(out, ensure_ascii=False))
        if u.path == "/api/status":
            st = load_state()
            segs = sorted([f for f in os.listdir(SEGS) if f.endswith(".mp4")])
            cfg = st.get("cfg", {})
            total = int(cfg.get("total_segments") or 0)
            done = st.get("done", 0)
            secs = st.get("seg_seconds") or []
            avg = (sum(secs) / len(secs)) if secs else 0
            return self._send(200, json.dumps({
                "running": RUNNING["on"],
                "msg": RUNNING["msg"],
                "done": done, "total": total,
                "avg": round(avg, 1),
                "eta_hours": round(avg * max(total - done, 0) / 3600, 2),
                "elapsed_hours": round((time.time() - st.get("started", time.time())) / 3600, 2),
                "segs": segs[-12:],
                "merged": st.get("merged", False),
                "last_frame": os.path.exists(os.path.join(FRAMES, "last.png")),
            }, ensure_ascii=False))
        if u.path.startswith("/segs/"):
            p = os.path.join(SEGS, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        if u.path.startswith("/frames/"):
            p = os.path.join(FRAMES, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "image/png")
        if u.path == "/long_final.mp4":
            p = os.path.join(HOME, "long2", "long_final.mp4")
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        return self._send(404, "not found", "text/plain")

    def do_POST(self):
        u = urlparse(self.path)
        n = int(self.headers.get("Content-Length") or 0)
        try:
            data = json.loads(self.rfile.read(n).decode("utf-8")) if n else {}
        except Exception:
            data = {}
        if u.path == "/api/upload":
            b64 = data.get("data", "")
            if "," in b64:
                b64 = b64.split(",", 1)[1]
            ext = data.get("ext") or ".png"
            upd = os.path.join(HOME, "long2", "uploads")
            os.makedirs(upd, exist_ok=True)
            path = os.path.join(upd, "%d_%s%s" % (int(time.time()), uuid.uuid4().hex[:6], ext))
            with open(path, "wb") as f:
                f.write(base64.b64decode(b64))
            w, h = image_size(path)
            fw, fh = fit_size(w, h, int(data.get("px") or 520000))
            return self._send(200, json.dumps({"path": path, "w": w, "h": h, "fit_w": fw, "fit_h": fh},
                                              ensure_ascii=False))
        if u.path == "/api/start":
            try:
                cfg = data["config"]
                cfg["total_segments"] = int(cfg["total_segments"])
            except Exception as e:
                return self._send(400, json.dumps({"error": str(e)}))
            with open(CFG_PATH, "w", encoding="utf-8") as f:
                json.dump(cfg, f, ensure_ascii=False, indent=1)
            ok = start_job(cfg)
            return self._send(200, json.dumps({"ok": ok}))
        if u.path == "/api/pause":
            STOP.set()
            return self._send(200, json.dumps({"ok": True}))
        return self._send(404, "not found", "text/plain")


if __name__ == "__main__":
    import atexit
    import webbrowser
    atexit.register(stop_server)
    port = int(os.environ.get("TELA_WINDOW_PORT", "7863"))
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", port), Handler)
    except OSError:
        print("port busy, opening page")
        webbrowser.open(f"http://127.0.0.1:{port}")
        raise SystemExit(0)
    print("=" * 58)
    print(f"  tela 长视频控制台: http://127.0.0.1:{port}")
    print("  关闭这个窗口 = 停止服务 + 释放显存（子进程一并退出）")
    print("=" * 58, flush=True)
    if os.environ.get("TELA_UI_NO_BROWSER") != "1":
        threading.Timer(1.2, lambda: webbrowser.open(f"http://127.0.0.1:{port}")).start()
    try:
        srv.serve_forever()
    finally:
        stop_server()
        print("已退出，显存已释放。", flush=True)
````

---

### `ui/colorjob.py`

- 文件路径：`D:\aipower\tela\ui/colorjob.py`
- 文件大小：30992 bytes
- 总行数：785
- SHA-256：`3404e136af8926e6ffd7cdbceabacd54486d42b98cd27389dd940c07af8fed4a`
- 是否完整：是（完整文件内容，原始顺序）

````python
"""tela 长视频链式生成器 —— 独立进程，端口 7862，完全不碰原来的控制台。

原理：每一段生成完成后抽出最后一帧，作为下一段的首帧，一段接一段串起来。
状态写进 state.json，中途断了重开还能接着跑。
"""
import base64
import json
import os
import shutil
import struct
import subprocess
import threading
import time
import urllib.error
import urllib.request
import uuid
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import urlparse, parse_qs

ROOT = os.path.dirname(os.path.abspath(__file__))
HOME = os.path.dirname(ROOT)
MODELS = os.path.join(HOME, "models")
SEGS = os.path.join(HOME, "long3", "segs")
FRAMES = os.path.join(HOME, "long3", "frames")
STATE_PATH = os.path.join(HOME, "long3", "state.json")
CFG_PATH = os.path.join(HOME, "long3", "config.json")
LOG_PATH = os.path.join(HOME, "long3", "run.log")
FFMPEG_BIN = os.path.join(
    os.environ.get("LOCALAPPDATA", ""), "Microsoft", "WinGet", "Packages",
    "Gyan.FFmpeg_Microsoft.Winget.Source_8wekyb3d8bbwe", "ffmpeg-9.1-full_build", "bin",
)
for d in (SEGS, FRAMES, os.path.join(HOME, "long3")):
    os.makedirs(d, exist_ok=True)

LOCK = threading.Lock()
STOP = threading.Event()
RUNNING = {"on": False, "thread": None, "msg": ""}


def tela_exe():
    for c in (os.path.join(HOME, "bin", "tela.exe"), os.path.join(HOME, "tela.exe")):
        if os.path.exists(c):
            return c
    return "tela.exe"


def ff(name):
    p = os.path.join(FFMPEG_BIN, name)
    return p if os.path.exists(p) else name


def image_size(path):
    """只读文件头拿宽高，支持 PNG / JPEG / GIF。"""
    try:
        with open(path, "rb") as f:
            b = f.read(64 * 1024)
    except OSError:
        return 0, 0
    if b[:8] == b"\x89PNG\r\n\x1a\n" and len(b) >= 24:
        return struct.unpack(">II", b[16:24])
    if b[:6] in (b"GIF87a", b"GIF89a") and len(b) >= 10:
        w, h = struct.unpack("<HH", b[6:10])
        return w, h
    if b[:2] == b"\xff\xd8":
        i = 2
        sof = (0xC0, 0xC1, 0xC2, 0xC3, 0xC5, 0xC6, 0xC7, 0xC9, 0xCA, 0xCB, 0xCD, 0xCE, 0xCF)
        while i < len(b) - 9:
            if b[i] != 0xFF:
                i += 1
                continue
            m = b[i + 1]
            if m in sof:
                h, w = struct.unpack(">HH", b[i + 5:i + 9])
                return w, h
            if m in (0xD8, 0xD9) or 0xD0 <= m <= 0xD7:
                i += 2
                continue
            i += 2 + struct.unpack(">H", b[i + 2:i + 4])[0]
    return 0, 0


def snap32(v):
    return max(32, int(round(v / 32.0)) * 32)


def fit_size(w, h, target_px):
    if not w or not h:
        return 0, 0
    r = w / h
    hh = (target_px / r) ** 0.5
    return snap32(hh * r), snap32(hh)


def log(msg):
    line = time.strftime("[%H:%M:%S] ") + msg
    try:
        with open(LOG_PATH, "a", encoding="utf-8") as f:
            f.write(line + "\n")
    except Exception:
        pass
    try:
        print(line, flush=True)
    except Exception:
        pass
    with LOCK:
        RUNNING["msg"] = msg


# ---------------- 子进程托管：主进程一死，子进程全跟着死 ----------------
def _make_job():
    """创建一个 KILL_ON_JOB_CLOSE 的 Job，主进程退出时连带杀掉所有子进程。"""
    try:
        import ctypes
        from ctypes import wintypes

        k32 = ctypes.WinDLL("kernel32", use_last_error=True)

        class IO_COUNTERS(ctypes.Structure):
            _fields_ = [("ReadOperationCount", ctypes.c_ulonglong),
                        ("WriteOperationCount", ctypes.c_ulonglong),
                        ("OtherOperationCount", ctypes.c_ulonglong),
                        ("ReadTransferCount", ctypes.c_ulonglong),
                        ("WriteTransferCount", ctypes.c_ulonglong),
                        ("OtherTransferCount", ctypes.c_ulonglong)]

        class BASIC(ctypes.Structure):
            _fields_ = [("PerProcessUserTimeLimit", ctypes.c_int64),
                        ("PerJobUserTimeLimit", ctypes.c_int64),
                        ("LimitFlags", wintypes.DWORD),
                        ("MinimumWorkingSetSize", ctypes.c_size_t),
                        ("MaximumWorkingSetSize", ctypes.c_size_t),
                        ("ActiveProcessLimit", wintypes.DWORD),
                        ("Affinity", ctypes.c_size_t),
                        ("PriorityClass", wintypes.DWORD),
                        ("SchedulingClass", wintypes.DWORD)]

        class EXT(ctypes.Structure):
            _fields_ = [("BasicLimitInformation", BASIC),
                        ("IoInfo", IO_COUNTERS),
                        ("ProcessMemoryLimit", ctypes.c_size_t),
                        ("JobMemoryLimit", ctypes.c_size_t),
                        ("PeakProcessMemoryUsed", ctypes.c_size_t),
                        ("PeakJobMemoryUsed", ctypes.c_size_t)]

        job = k32.CreateJobObjectW(None, None)
        if not job:
            return None, None
        info = EXT()
        info.BasicLimitInformation.LimitFlags = 0x2000  # KILL_ON_JOB_CLOSE
        k32.SetInformationJobObject(job, 9, ctypes.byref(info), ctypes.sizeof(info))
        return job, k32
    except Exception as e:
        print("job init failed:", e)
        return None, None


JOB, K32 = _make_job()


def adopt(pid):
    """把子进程拉进 Job，父进程死了它活不了。"""
    if not JOB or not K32:
        return
    try:
        h = K32.OpenProcess(0x1F0FFF, False, pid)
        if h:
            K32.AssignProcessToJobObject(JOB, h)
            K32.CloseHandle(h)
    except Exception:
        pass


def load_state():
    if os.path.exists(STATE_PATH):
        try:
            return json.load(open(STATE_PATH, encoding="utf-8"))
        except Exception:
            pass
    return {}


def save_state(st):
    tmp = STATE_PATH + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(st, f, ensure_ascii=False, indent=1)
    os.replace(tmp, STATE_PATH)


def env():
    e = os.environ.copy()
    e["TELA_MODELS"] = MODELS
    if os.path.isdir(FFMPEG_BIN):
        e["PATH"] = FFMPEG_BIN + os.pathsep + e.get("PATH", "")
    e["PYTHONIOENCODING"] = "utf-8"
    return e


# ---------------- 常驻服务（省掉每段重复加载 20GB 权重） ----------------
SERVER = {"proc": None, "key": None}
SERVE_PORT = 8770


def _healthy():
    try:
        with urllib.request.urlopen("http://127.0.0.1:%d/health" % SERVE_PORT, timeout=3) as r:
            d = json.loads(r.read().decode())
            return bool(d.get("ready")) and d.get("status") == "ok"
    except Exception:
        return False


def stop_server():
    p = SERVER.get("proc")
    if p and p.poll() is None:
        try:
            p.kill()
        except Exception:
            pass
    SERVER["proc"] = None
    SERVER["key"] = None


def ensure_server(cfg):
    key = json.dumps([cfg.get("checkpoint"), cfg.get("lora_file"), cfg.get("speed"),
                      cfg.get("vram")], sort_keys=True)
    if SERVER["proc"] and SERVER["proc"].poll() is None and SERVER["key"] == key:
        return True
    stop_server()
    time.sleep(1)
    cmd = [tela_exe(), "serve",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]
    if cfg.get("lora_file") and str(cfg.get("speed")) in ("4", "8"):
        cmd += ["--lora", cfg["lora_file"] + ":1.0"]
    cmd += ["--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--listen", "127.0.0.1:%d" % SERVE_PORT]
    log("启动常驻服务（只加载一次，后续每段复用，约 30 秒）…")
    try:
        # 不隐藏窗口、不吞输出：tela serve 的日志直接打在 cmd 里
        p = subprocess.Popen(cmd, stdout=None, stderr=None, env=env(), cwd=HOME)
        adopt(p.pid)
    except Exception as e:
        log("常驻服务启动异常: %s" % e)
        return False
    t0 = time.time()
    while time.time() - t0 < 180:
        time.sleep(2)
        if _healthy():
            SERVER["proc"] = p
            SERVER["key"] = key
            log("常驻服务就绪，用时 %.0f 秒" % (time.time() - t0))
            return True
        if p.poll() is not None:
            log("常驻服务退出了，改用命令行模式")
            return False
    try:
        p.kill()
    except Exception:
        pass
    log("常驻服务超时，改用命令行模式")
    return False


def strip_audio(path):
    """0.5.x 的 serve 会带音轨，这里用流拷贝快速剥掉（不重新编码）。"""
    tmp = path + ".na.mp4"
    try:
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-i", path,
                        "-c", "copy", "-an", tmp],
                       capture_output=True, timeout=180,
                       creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
        if os.path.exists(tmp) and os.path.getsize(tmp) > 10000:
            os.remove(path)
            os.replace(tmp, path)
    except Exception:
        if os.path.exists(tmp):
            try:
                os.remove(tmp)
            except OSError:
                pass


def run_segment_serve(cfg, idx, first, out_path, prompt):
    w, h = int(cfg["width"]), int(cfg["height"])
    frames = int(cfg.get("frames") or 209)
    seed = int(cfg.get("seed") or 1000) + idx
    body = {"prompt": prompt, "frames": frames, "seed": seed,
            "size": "%dx%d" % (w, h), "audio": "none"}
    if first:
        body["first_frame"] = first
    try:
        req = urllib.request.Request("http://127.0.0.1:%d/v1/videos" % SERVE_PORT,
                                     data=json.dumps(body).encode(),
                                     headers={"Content-Type": "application/json"})
        with urllib.request.urlopen(req, timeout=60) as r:
            job = json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        log("提交失败 %s: %s" % (e.code, e.read().decode("utf-8", "replace")[:200]))
        return False
    except Exception as e:
        log("提交异常: %s" % e)
        return False

    vid = job.get("id")
    if not vid:
        log("服务没给任务 id: %s" % str(job)[:160])
        return False

    t0 = time.time()
    while time.time() - t0 < 3600:
        if STOP.is_set():
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return False
        time.sleep(3)
        try:
            with urllib.request.urlopen("http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid),
                                        timeout=10) as r:
                j = json.loads(r.read().decode())
        except Exception:
            continue
        st = j.get("status")
        RUNNING["msg"] = "第 %d 段渲染中 %s%%（常驻模式）" % (idx, j.get("progress") or 0)
        if st == "completed":
            try:
                with urllib.request.urlopen(
                        "http://127.0.0.1:%d/v1/videos/%s/content" % (SERVE_PORT, vid), timeout=600) as r:
                    data = r.read()
                with open(out_path, "wb") as f:
                    f.write(data)
                if cfg.get("strip_audio", True):
                    strip_audio(out_path)
            except Exception as e:
                log("取回视频失败: %s" % e)
                return False
            try:
                urllib.request.urlopen(urllib.request.Request(
                    "http://127.0.0.1:%d/v1/videos/%s" % (SERVE_PORT, vid), method="DELETE"), timeout=10)
            except Exception:
                pass
            return os.path.exists(out_path) and os.path.getsize(out_path) > 20000
        if st == "failed":
            log("服务返回失败: %s" % str(j.get("error"))[:200])
            return False
    return False


def prepare_prompt(cfg):
    prompt = (cfg.get("prompt") or "").strip()
    if "non_diegetic_music" not in prompt.lower():
        prompt += ("\n\noverall_soundscape: Natural ambience that matches the scene. "
                   "No background music.\nnon_diegetic_music: N/A")
    return prompt


def build_cmd(cfg, idx, first_frame, out_path):
    w, h = int(cfg["width"]), int(cfg["height"])
    frames = int(cfg.get("frames") or 209)
    seed = int(cfg.get("seed") or 1000) + idx
    prompt = prepare_prompt(cfg)

    cmd = [tela_exe(), "render",
           "--checkpoint", cfg.get("checkpoint") or "minimax_h3_fl2va_pruned_int8_convrot.safetensors",
           "--quant", "dit=int8", "--quant", "vae-video-dec=int8"]

    speed = str(cfg.get("speed") or "4")
    lora = cfg.get("lora_file") or ""
    if speed == "4" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0",
                "--shift", "6/3", "--steps", "4"]
    elif speed == "8" and lora:
        cmd += ["--lora", lora + ":1.0", "--sampler", "euler", "--cfg", "1.0", "--shift", "6/3",
                "--knots", "1.0,0.976744,0.947368,0.909091,0.857143,0.782609,0.666667,0.461538,0.0"]
    else:
        cmd += ["--lora", "none", "--sampler", "euler", "--cfg", "1.0", "--shift", "12/3",
                "--steps", str(cfg.get("steps") or 25)]

    if first_frame:
        cmd += ["--first-frame", first_frame]
    cmd += ["--size", f"{w}x{h}", "--frames", str(frames), "--seed", str(seed)]
    cmd += ["--audio", "none", "--vram-budget", str(cfg.get("vram") or "8gb")]
    cmd += ["--prompt", prompt, "-o", out_path]
    return cmd


def run_cmd(cmd, timeout=3600):
    p = subprocess.Popen(cmd, stdout=subprocess.PIPE, stderr=subprocess.STDOUT,
                         env=env(), cwd=HOME, bufsize=0,
                         creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    adopt(p.pid)
    tail = []
    for raw in iter(p.stdout.readline, b""):
        line = raw.decode("utf-8", "replace").rstrip()
        if line:
            tail.append(line)
            tail = tail[-40:]
            if "render ·" in line or "[tela:perf" in line or "error" in line.lower():
                log("   " + line[:180])
    p.wait()
    return p.returncode, tail


def seg_avg_rgb(path):
    """整段平均色：每帧缩成 1 像素再求均值，用来判断这段偏了多少"""
    try:
        out = subprocess.run(
            [ff("ffmpeg.exe"), "-v", "error", "-i", path,
             "-vf", "scale=1:1:flags=area", "-f", "rawvideo", "-pix_fmt", "rgb24", "-"],
            capture_output=True, timeout=600,
            creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0)).stdout
    except Exception:
        return None
    if len(out) < 3:
        return None
    n = len(out) // 3
    return tuple(sum(out[i * 3 + c] for i in range(n)) / n for c in range(3))


def lum_at(path, last=False):
    """取首帧或末帧的平均亮度（0-255）。首帧不用 select，直接读第一帧。"""
    args = [ff("ffmpeg.exe"), "-v", "error"]
    if last:
        args += ["-sseof", "-0.2"]
    args += ["-i", path, "-vf", "scale=1:1:flags=area", "-vframes", "1",
             "-f", "rawvideo", "-pix_fmt", "rgb24", "-"]
    try:
        r = subprocess.run(args, capture_output=True, timeout=180,
                           creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    except Exception:
        return None
    if len(r.stdout) < 3:
        return None
    return sum(r.stdout[:3]) / 3.0


def color_fix(src, dst, target, lo=0.65, hi=1.85):
    """把这段的平均亮度拉回基准。三通道同倍增益，只改明暗不改色相。"""
    cur = seg_avg_rgb(src)
    if not cur or not target:
        return False
    c_lum = sum(cur) / 3.0
    t_lum = sum(target) / 3.0
    if c_lum < 1.0:
        return False
    gain = min(max(t_lum / c_lum, lo), hi)
    if abs(gain - 1.0) < 0.02:
        return False
    vf = "lutrgb=r='clip(val*%.4f,0,255)':g='clip(val*%.4f,0,255)':b='clip(val*%.4f,0,255)'" % (
        gain, gain, gain)
    try:
        subprocess.run([ff("ffmpeg.exe"), "-v", "error", "-y", "-i", src,
                        "-vf", vf, "-c:v", "libx264", "-crf", "16",
                        "-pix_fmt", "yuv420p", "-an", dst],
                       capture_output=True, timeout=1800,
                       creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    except Exception:
        return False
    return os.path.exists(dst) and os.path.getsize(dst) > 20000


def grab_frame(mp4, out_png, last=True):
    """从视频里抽最后一帧（或第一帧）"""
    tmp = out_png.replace(".png", "_tmp.png")
    if os.path.exists(tmp):
        os.remove(tmp)
    vf = "select=eq(n\\,%s)" % ("99999" if last else "0")
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y"]
    if last:
        cmd += ["-sseof", "-0.4"]
    cmd += ["-i", mp4, "-update", "1", "-vframes", "1", "-q:v", "2", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-i", mp4,
           "-vf", vf, "-vframes", "1", tmp]
    subprocess.run(cmd, capture_output=True, timeout=180,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(tmp) and os.path.getsize(tmp) > 1000:
        os.replace(tmp, out_png)
        return True
    return False


def loop(cfg):
    total = int(cfg["total_segments"])
    anchor_every = int(cfg.get("anchor_every") or 0)
    st = load_state()
    key = json.dumps({k: cfg.get(k) for k in
                      ("width", "height", "frames", "total_segments", "prompt",
                       "speed", "anchor_every", "first_image", "checkpoint", "lora_file")},
                     sort_keys=True)
    if st.get("key") != key:
        # 配置变了：旧分段不能复用，归档后重头来
        if os.path.isdir(SEGS) and os.listdir(SEGS):
            arch = SEGS + "_" + time.strftime("%m%d_%H%M%S")
            try:
                os.replace(SEGS, arch)
                os.makedirs(SEGS, exist_ok=True)
                log("配置有变化，旧分段已归档到 " + os.path.basename(arch))
            except OSError as e:
                log("归档旧分段失败: %s" % e)
        st = {"key": key}
    st["cfg"] = cfg
    st.setdefault("done", 0)
    st.setdefault("started", time.time())
    st.setdefault("seg_seconds", [])
    save_state(st)

    log(f"开始：目标 {total} 段，已完成 {st['done']} 段")
    last_png = os.path.join(FRAMES, "last.png")
    anchor_png = os.path.join(FRAMES, "anchor.png")

    while st["done"] < total:
        if STOP.is_set():
            log("收到暂停指令，停在 %d/%d 段，状态已保存" % (st["done"], total))
            break
        idx = st["done"] + 1
        seg_path = os.path.join(SEGS, "seg_%04d.mp4" % idx)

        if os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
            log(f"第 {idx} 段已存在，跳过")
            st["done"] = idx
            save_state(st)
            continue

        first = None
        if idx == 1:
            fi = cfg.get("first_image") or ""
            if fi and os.path.exists(fi):
                first = fi
                log("第 1 段：用你给的起始图起头")
            else:
                log("第 1 段：纯文字起头")
        elif anchor_every and idx > 1 and (idx - 1) % anchor_every == 0 and os.path.exists(anchor_png):
            first = anchor_png
            log(f"第 {idx} 段：回到锚点重新起头（压漂移）")
        elif os.path.exists(last_png):
            first = last_png
        else:
            log(f"第 {idx} 段：找不到上一段末帧，退回文生")
        if first is None and idx > 1:
            log(f"第 {idx} 段：缺少接续帧，仍按文生继续")

        cmd = build_cmd(cfg, idx, first, seg_path)
        t0 = time.time()
        ok = False

        # 优先走常驻服务（省掉每段重复加载），失败自动回落命令行
        if cfg.get("use_serve", True) and ensure_server(cfg):
            ok = run_segment_serve(cfg, idx, first, seg_path, prepare_prompt(cfg))
            if not ok:
                log("常驻模式这段没成，换命令行重试")

        if not ok:
            for attempt in range(1, 4):
                code, tail = run_cmd(cmd)
                if code == 0 and os.path.exists(seg_path) and os.path.getsize(seg_path) > 20000:
                    ok = True
                    break
                log(f"第 {idx} 段第 {attempt} 次失败（code={code}），重试")
                if STOP.is_set():
                    break
                time.sleep(5)
        if not ok:
            log(f"第 {idx} 段连续失败，暂停。修好后重新启动会从这里继续")
            st["paused_at"] = idx
            save_state(st)
            break

        dt = time.time() - t0
        st["seg_seconds"].append(round(dt, 1))

        # 关键：每段生成后立刻把颜色拉回第 1 段的基准色，再从这个校正过的末帧接下一段，
        # 漂移就不会累积（这是社区治长视频发黑的标准做法）
        final_seg = seg_path
        if cfg.get("color_fix", True):
            if idx == 1:
                cur = seg_avg_rgb(seg_path)
                if cur:
                    st["base_rgb"] = list(cur)
                    log("基准色已定：平均亮度 %.1f（后面每段都往它靠）" % (sum(cur) / 3))
            else:
                tgt = st.get("base_rgb")
                if tgt:
                    fixed_path = seg_path.replace(".mp4", "_fix.mp4")
                    b4 = seg_avg_rgb(seg_path) or (0, 0, 0)
                    if color_fix(seg_path, fixed_path, tgt):
                        final_seg = fixed_path
                        af = seg_avg_rgb(fixed_path) or (0, 0, 0)
                        log("第 %d 段亮度校正：%.1f → %.1f（基准 %.1f）" % (
                            idx, sum(b4) / 3, sum(af) / 3, sum(tgt) / 3))
                    else:
                        log("第 %d 段本来就在基准附近，跳过" % idx)

        frame_ok = grab_frame(final_seg, last_png, last=True)
        if frame_ok:
            try:
                shutil.copyfile(last_png, os.path.join(FRAMES, "s_%04d.png" % idx))
            except OSError:
                pass
        if idx == 1 and frame_ok:
            grab_frame(final_seg, anchor_png, last=False)
        st["done"] = idx
        st["last_frame"] = last_png
        save_state(st)

        avg = sum(st["seg_seconds"]) / len(st["seg_seconds"])
        eta = avg * (total - idx) / 3600
        log(f"第 {idx}/{total} 段完成 {dt:.0f}s，平均 {avg:.0f}s/段，预计还要 {eta:.1f} 小时")

    if st["done"] >= total:
        log("全部段完成，开始拼接")
        merge(cfg, st)
        st["merged"] = True
        save_state(st)
    stop_server()
    RUNNING["on"] = False


def merge(cfg, st):
    total = st["done"]
    lst = os.path.join(HOME, "long3", "concat.txt")
    with open(lst, "w", encoding="utf-8") as f:
        for i in range(1, total + 1):
            base = os.path.join(SEGS, "seg_%04d" % i)
            p = (base + "_fix.mp4") if os.path.exists(base + "_fix.mp4") else (base + ".mp4")
            p = p.replace("\\", "/")
            f.write("file '%s'\n" % p)
    out = os.path.join(HOME, "long3", "long_final.mp4")
    # 统一重编码再拼：分段里混着 tela 原生编码和校正后的 libx264，
    # 直接 -c copy 会遇到参数不一致（花屏/时长错乱）
    cmd = [ff("ffmpeg.exe"), "-v", "error", "-y", "-f", "concat", "-safe", "0",
           "-i", lst, "-c:v", "libx264", "-crf", "18", "-pix_fmt", "yuv420p", "-an", out]
    subprocess.run(cmd, capture_output=True, timeout=1800,
                   creationflags=getattr(subprocess, "CREATE_NO_WINDOW", 0))
    if os.path.exists(out):
        log(f"拼接完成: {out} ({os.path.getsize(out)/1e6:.0f} MB)")
    else:
        log("拼接失败，分段文件都在 long/segs 里")


def start_job(cfg):
    if RUNNING["on"]:
        return False
    STOP.clear()
    RUNNING["on"] = True
    RUNNING["msg"] = "启动中"
    t = threading.Thread(target=loop, args=(cfg,), daemon=True)
    t.start()
    RUNNING["thread"] = t
    return True


class Handler(BaseHTTPRequestHandler):
    protocol_version = "HTTP/1.1"

    def log_message(self, *a):
        pass

    def _send(self, code, body, ctype="application/json; charset=utf-8"):
        if isinstance(body, str):
            body = body.encode("utf-8")
        self.send_response(code)
        self.send_header("Content-Type", ctype)
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        u = urlparse(self.path)
        q = parse_qs(u.query)
        if u.path in ("/", "/index.html"):
            with open(os.path.join(ROOT, "colorjob.html"), "rb") as f:
                return self._send(200, f.read(), "text/html; charset=utf-8")
        if u.path == "/api/models":
            out = {"checkpoints": [], "loras": []}
            for sub, key in (("diffusion_models", "checkpoints"), ("loras", "loras")):
                p = os.path.join(MODELS, sub)
                if os.path.isdir(p):
                    out[key] = sorted(f for f in os.listdir(p) if f.endswith(".safetensors"))
            return self._send(200, json.dumps(out, ensure_ascii=False))
        if u.path == "/api/status":
            st = load_state()
            segs = sorted([f for f in os.listdir(SEGS) if f.endswith(".mp4")])
            cfg = st.get("cfg", {})
            total = int(cfg.get("total_segments") or 0)
            done = st.get("done", 0)
            secs = st.get("seg_seconds") or []
            avg = (sum(secs) / len(secs)) if secs else 0
            return self._send(200, json.dumps({
                "running": RUNNING["on"],
                "msg": RUNNING["msg"],
                "done": done, "total": total,
                "avg": round(avg, 1),
                "eta_hours": round(avg * max(total - done, 0) / 3600, 2),
                "elapsed_hours": round((time.time() - st.get("started", time.time())) / 3600, 2),
                "segs": segs[-12:],
                "merged": st.get("merged", False),
                "last_frame": os.path.exists(os.path.join(FRAMES, "last.png")),
            }, ensure_ascii=False))
        if u.path.startswith("/segs/"):
            p = os.path.join(SEGS, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        if u.path.startswith("/frames/"):
            p = os.path.join(FRAMES, os.path.basename(u.path))
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "image/png")
        if u.path == "/long_final.mp4":
            p = os.path.join(HOME, "long3", "long_final.mp4")
            if not os.path.exists(p):
                return self._send(404, "not found", "text/plain")
            data = open(p, "rb").read()
            return self._send(200, data, "video/mp4")
        return self._send(404, "not found", "text/plain")

    def do_POST(self):
        u = urlparse(self.path)
        n = int(self.headers.get("Content-Length") or 0)
        try:
            data = json.loads(self.rfile.read(n).decode("utf-8")) if n else {}
        except Exception:
            data = {}
        if u.path == "/api/upload":
            b64 = data.get("data", "")
            if "," in b64:
                b64 = b64.split(",", 1)[1]
            ext = data.get("ext") or ".png"
            upd = os.path.join(HOME, "long3", "uploads")
            os.makedirs(upd, exist_ok=True)
            path = os.path.join(upd, "%d_%s%s" % (int(time.time()), uuid.uuid4().hex[:6], ext))
            with open(path, "wb") as f:
                f.write(base64.b64decode(b64))
            w, h = image_size(path)
            fw, fh = fit_size(w, h, int(data.get("px") or 520000))
            return self._send(200, json.dumps({"path": path, "w": w, "h": h, "fit_w": fw, "fit_h": fh},
                                              ensure_ascii=False))
        if u.path == "/api/start":
            try:
                cfg = data["config"]
                cfg["total_segments"] = int(cfg["total_segments"])
            except Exception as e:
                return self._send(400, json.dumps({"error": str(e)}))
            with open(CFG_PATH, "w", encoding="utf-8") as f:
                json.dump(cfg, f, ensure_ascii=False, indent=1)
            ok = start_job(cfg)
            return self._send(200, json.dumps({"ok": ok}))
        if u.path == "/api/pause":
            STOP.set()
            return self._send(200, json.dumps({"ok": True}))
        return self._send(404, "not found", "text/plain")


if __name__ == "__main__":
    import atexit
    import webbrowser
    atexit.register(stop_server)
    port = int(os.environ.get("TELA_COLOR_PORT", "7865"))
    try:
        srv = ThreadingHTTPServer(("127.0.0.1", port), Handler)
    except OSError:
        print("port busy, opening page")
        webbrowser.open(f"http://127.0.0.1:{port}")
        raise SystemExit(0)
    print("=" * 58)
    print(f"  tela 长视频控制台: http://127.0.0.1:{port}")
    print("  关闭这个窗口 = 停止服务 + 释放显存（子进程一并退出）")
    print("=" * 58, flush=True)
    if os.environ.get("TELA_UI_NO_BROWSER") != "1":
        threading.Timer(1.2, lambda: webbrowser.open(f"http://127.0.0.1:{port}")).start()
    try:
        srv.serve_forever()
    finally:
        stop_server()
        print("已退出，显存已释放。", flush=True)
````

---

## 二、启动脚本 BAT

### `启动控制台.bat`

- 文件路径：`D:\aipower\tela\启动控制台.bat`
- 文件大小：670 bytes
- 总行数：25
- SHA-256：`90854576a5f49e9bfc3932487f7906d13dfd040428dbf1d98a9bad42231c1c69`
- 是否完整：是

````bat
@echo off
cd /d "%~dp0"

netstat -ano | findstr /C:":7861" | findstr /C:"LISTENING" >nul 2>&1
if %errorlevel%==0 (
  echo Service already running on port 7861.
echo If you just changed code, close that window first.
start "" "http://127.0.0.1:7861"
timeout /t 2 >nul 2>&1
  exit /b
)

set "PY=D:\aipower\.venv\Scripts\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\.workbuddy\binaries\python\versions\3.13.12\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\AppData\Local\Programs\Python\Python311\python.exe"
if not exist "%PY%" set "PY=python"

"%PY%" "%~dp0ui\server.py"

echo.
echo Server stopped. Press any key to close.
pause >nul
````

---

### `长视频.bat`

- 文件路径：`D:\aipower\tela\长视频.bat`
- 文件大小：692 bytes
- 总行数：26
- SHA-256：`f21713a9f1a559b10e4a83446c4b8e3b047932938e3f5bff279fc84cbfde3cb4`
- 是否完整：是

````bat
@echo off
cd /d "%~dp0"
set PYTHONIOENCODING=utf-8

netstat -ano | findstr /C:":7862" | findstr /C:"LISTENING" >nul 2>&1
if %errorlevel%==0 (
  echo Service already running on port 7862.
echo If you just changed code, close that window first.
start "" "http://127.0.0.1:7862"
timeout /t 2 >nul 2>&1
  exit /b
)

set "PY=D:\aipower\.venv\Scripts\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\.workbuddy\binaries\python\versions\3.13.12\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\AppData\Local\Programs\Python\Python311\python.exe"
if not exist "%PY%" set "PY=python"

"%PY%" "%~dp0ui\longjob.py"

echo.
echo Stopped. Press any key to close.
pause >nul
````

---

### `长镜头.bat`

- 文件路径：`D:\aipower\tela\长镜头.bat`
- 文件大小：694 bytes
- 总行数：26
- SHA-256：`cb530e8ed8af9d08bd25f74d32603714e51f402ddeb5c25cd3d37000c091f5d8`
- 是否完整：是

````bat
@echo off
cd /d "%~dp0"
set PYTHONIOENCODING=utf-8

netstat -ano | findstr /C:":7863" | findstr /C:"LISTENING" >nul 2>&1
if %errorlevel%==0 (
  echo Service already running on port 7863.
echo If you just changed code, close that window first.
start "" "http://127.0.0.1:7863"
timeout /t 2 >nul 2>&1
  exit /b
)

set "PY=D:\aipower\.venv\Scripts\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\.workbuddy\binaries\python\versions\3.13.12\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\AppData\Local\Programs\Python\Python311\python.exe"
if not exist "%PY%" set "PY=python"

"%PY%" "%~dp0ui\windowjob.py"

echo.
echo Stopped. Press any key to close.
pause >nul
````

---

### `锁人物.bat`

- 文件路径：`D:\aipower\tela\锁人物.bat`
- 文件大小：691 bytes
- 总行数：26
- SHA-256：`064a1f2e7aeadf1b5ea55ee6238bd45895ec2a6d883fecef6dd4a8f458f6b555`
- 是否完整：是

````bat
@echo off
cd /d "%~dp0"
set PYTHONIOENCODING=utf-8

netstat -ano | findstr /C:":7864" | findstr /C:"LISTENING" >nul 2>&1
if %errorlevel%==0 (
  echo Service already running on port 7864.
echo If you just changed code, close that window first.
start "" "http://127.0.0.1:7864"
timeout /t 2 >nul 2>&1
  exit /b
)

set "PY=D:\aipower\.venv\Scripts\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\.workbuddy\binaries\python\versions\3.13.12\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\AppData\Local\Programs\Python\Python311\python.exe"
if not exist "%PY%" set "PY=python"

"%PY%" "%~dp0ui\refjob.py"

echo.
echo Stopped. Press any key to close.
pause >nul
````

---

### `稳色长视频.bat`

- 文件路径：`D:\aipower\tela\稳色长视频.bat`
- 文件大小：668 bytes
- 总行数：23
- SHA-256：`9eb438d3e99b6f681daa87f482f74007f75cfa401e8263071c480026dc52d916`
- 是否完整：是

````bat
@echo off
cd /d "%~dp0"
set PYTHONIOENCODING=utf-8

netstat -ano | findstr /C:":7865" | findstr /C:"LISTENING" >nul 2>&1
if %errorlevel%==0 (
  echo Service already running on port 7865.
  echo If you just changed code, close that window first.
  start "" "http://127.0.0.1:7865"
  timeout /t 3 >nul
  exit /b
)

set "PY=D:\aipower\.venv\Scripts\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\.workbuddy\binaries\python\versions\3.13.12\python.exe"
if not exist "%PY%" set "PY=C:\Users\HP\AppData\Local\Programs\Python\Python311\python.exe"
if not exist "%PY%" set "PY=python"

"%PY%" "%~dp0ui\colorjob.py"

echo.
echo Stopped. Press any key to close.
pause >nul
````

---

## 三、辅助脚本

### `long/_test_serve.py`

- 文件路径：`D:\aipower\tela\long/_test_serve.py`
- 文件大小：1608 bytes
- 总行数：47
- SHA-256：`53ca126edef1904eb17bf8262d5d2085351fbd9e7f845767c340c4c93f37cf35`
- 是否完整：是

````python
import json
import time
import urllib.request

BASE = "http://127.0.0.1:8770"


def post(path, body):
    req = urllib.request.Request(BASE + path, data=json.dumps(body).encode(),
                                 headers={"Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return r.status, json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode()[:500]


def get(path):
    with urllib.request.urlopen(BASE + path, timeout=30) as r:
        return json.loads(r.read().decode())


body = {
    "prompt": "A slow forward tracking shot through a sunlit Italian stone alley, warm afternoon light, film grain.",
    "frames": 73,
    "seed": 5,
    "size": "640x384",
    "first_frame": r"D:\aipower\tela\long\frames\last.png",
}
code, res = post("/v1/videos", body)
print("POST status", code)
print("resp", json.dumps(res, ensure_ascii=False)[:400] if isinstance(res, dict) else res)

if code == 202:
    vid = res["id"]
    t0 = time.time()
    while time.time() - t0 < 600:
        time.sleep(5)
        j = get("/v1/videos/" + vid)
        print("  ", j.get("status"), j.get("progress"), "elapsed", j.get("elapsed_s"), "err", j.get("error"))
        if j.get("status") in ("completed", "failed"):
            break
    if j.get("status") == "completed":
        with urllib.request.urlopen(BASE + "/v1/videos/" + vid + "/content", timeout=120) as r:
            data = r.read()
        open(r"D:\aipower\tela\long\serve_test.mp4", "wb").write(data)
        print("saved bytes", len(data))
````

---

## 四、重点代码位置行号索引

| 函数/调用 | 文件 | 行号 |
|---|---|---:|
| `build_cmd()` | `ui/server.py` | 145 |
| `run_job()` | `ui/server.py` | 262 |
| `subprocess.Popen() [GPU]` | `ui/server.py` | 269 |
| `subprocess.run() [nvidia-smi]` | `ui/server.py` | 406 |
| `build_cmd()` | `ui/refjob.py` | 129 |
| `run_job()` | `ui/refjob.py` | 153 |
| `subprocess.Popen() [GPU]` | `ui/refjob.py` | 159 |
| `subprocess.run() [亮度采样]` | `ui/refjob.py` | 179 |
| `subprocess.run() [ffmpeg 校正]` | `ui/refjob.py` | 205 |
| `long_loop()` | `ui/refjob.py` | 236 |
| `subprocess.run() [GPU CLI]` | `ui/refjob.py` | 285 |
| `subprocess.run() [concat]` | `ui/refjob.py` | 330 |
| `p.kill()` | `ui/refjob.py` | 505 |
| `_make_job() [Job Object 创建]` | `ui/longjob.py` | 110 |
| `CreateJobObjectW` | `ui/longjob.py` | 145 |
| `JOB KILL_ON_JOB_CLOSE 0x2000` | `ui/longjob.py` | 149 |
| `adopt() [Job Object 绑定]` | `ui/longjob.py` | 160 |
| `AssignProcessToJobObject` | `ui/longjob.py` | 167 |
| `load_state()` | `ui/longjob.py` | 173 |
| `save_state()` | `ui/longjob.py` | 182 |
| `_healthy()` | `ui/longjob.py` | 203 |
| `stop_server()` | `ui/longjob.py` | 212 |
| `p.kill()` | `ui/longjob.py` | 216 |
| `ensure_server()` | `ui/longjob.py` | 223 |
| `subprocess.Popen() [tela serve]` | `ui/longjob.py` | 240 |
| `p.kill() [serve 超时]` | `ui/longjob.py` | 257 |
| `subprocess.run() [剥音轨]` | `ui/longjob.py` | 268 |
| `build_cmd()` | `ui/longjob.py` | 359 |
| `run_cmd()` | `ui/longjob.py` | 389 |
| `subprocess.Popen() [GPU CLI fallback]` | `ui/longjob.py` | 390 |
| `subprocess.run() [抽帧]` | `ui/longjob.py` | 416 |
| `merge()` | `ui/longjob.py` | 544 |
| `subprocess.run() [concat]` | `ui/longjob.py` | 554 |
| `_make_job() [Job Object 创建]` | `ui/windowjob.py` | 110 |
| `CreateJobObjectW` | `ui/windowjob.py` | 145 |
| `JOB KILL_ON_JOB_CLOSE 0x2000` | `ui/windowjob.py` | 149 |
| `adopt() [Job Object 绑定]` | `ui/windowjob.py` | 160 |
| `AssignProcessToJobObject` | `ui/windowjob.py` | 167 |
| `load_state()` | `ui/windowjob.py` | 173 |
| `save_state()` | `ui/windowjob.py` | 182 |
| `_healthy()` | `ui/windowjob.py` | 203 |
| `stop_server()` | `ui/windowjob.py` | 212 |
| `p.kill()` | `ui/windowjob.py` | 216 |
| `ensure_server()` | `ui/windowjob.py` | 223 |
| `subprocess.Popen() [tela serve]` | `ui/windowjob.py` | 240 |
| `p.kill() [serve 超时]` | `ui/windowjob.py` | 257 |
| `build_cmd()` | `ui/windowjob.py` | 366 |
| `run_cmd()` | `ui/windowjob.py` | 402 |
| `subprocess.Popen() [GPU CLI fallback]` | `ui/windowjob.py` | 403 |
| `merge()` | `ui/windowjob.py` | 557 |
| `subprocess.run() [concat]` | `ui/windowjob.py` | 567 |
| `_make_job() [Job Object 创建]` | `ui/colorjob.py` | 110 |
| `CreateJobObjectW` | `ui/colorjob.py` | 145 |
| `JOB KILL_ON_JOB_CLOSE 0x2000` | `ui/colorjob.py` | 149 |
| `adopt() [Job Object 绑定]` | `ui/colorjob.py` | 160 |
| `AssignProcessToJobObject` | `ui/colorjob.py` | 167 |
| `load_state()` | `ui/colorjob.py` | 173 |
| `save_state()` | `ui/colorjob.py` | 182 |
| `_healthy()` | `ui/colorjob.py` | 203 |
| `stop_server()` | `ui/colorjob.py` | 212 |
| `p.kill()` | `ui/colorjob.py` | 216 |
| `ensure_server()` | `ui/colorjob.py` | 223 |
| `subprocess.Popen() [tela serve]` | `ui/colorjob.py` | 240 |
| `p.kill() [serve 超时]` | `ui/colorjob.py` | 257 |
| `build_cmd()` | `ui/colorjob.py` | 359 |
| `run_cmd()` | `ui/colorjob.py` | 389 |
| `subprocess.Popen() [GPU CLI fallback]` | `ui/colorjob.py` | 390 |
| `merge()` | `ui/colorjob.py` | 625 |
| `subprocess.run() [concat]` | `ui/colorjob.py` | 639 |

## 五、现状补充说明（仅描述，不提出修改）

### 五个 Web 服务启动命令

| 服务 | 启动 BAT | 端口 | 入口脚本 |
|---|---|---:|---|
| 主控制台 | `启动控制台.bat` | 7861 | `ui/server.py` |
| 长视频 | `长视频.bat` | 7862 | `ui/longjob.py` |
| 长镜头 | `长镜头.bat` | 7863 | `ui/windowjob.py` |
| 锁人物 | `锁人物.bat` | 7864 | `ui/refjob.py` |
| 稳色长视频 | `稳色长视频.bat` | 7865 | `ui/colorjob.py` |

### 哪些服务启动 tela serve

- `ui/longjob.py`、`ui/windowjob.py`、`ui/colorjob.py` 的 `ensure_server()` 会启动 `tela serve`（CLI 回落时启动 `tela render`）。
- 三者的 `SERVE_PORT` 均为 8770，各自持有 `SERVER["proc"]`，`stop_server()` 会 kill 自己持有的进程。

### 哪些服务直接启动 tela render

- `ui/server.py` 的 `run_job()`（CLI Popen）。
- `ui/refjob.py` 的 `run_job()`（CLI Popen）与 `long_loop()`（CLI subprocess.run）。
- `ui/longjob.py` / `ui/windowjob.py` / `ui/colorjob.py` 的 `run_cmd()`（serve 失败时的 CLI 回落）。

### 任务状态判定

- 主控制台 / refjob：`run_job()` 以 `proc.returncode == 0` 且输出文件存在 ⇒ `完成`，否则 `失败`；状态存内存 `JOBS`。
- 三套长视频：`state.json` 的 `done` 计数 + `RUNNING["on"]`；每段以 `run_cmd()` 返回码或 serve 的 `status=="completed"` 判定；全部完成后 `merge()` 写 `merged=true`。
- refjob 长任务：`LONG_JOBS` 内存字典 + `refup/long_state.json` 的 `done` 分段计数。

### 哪些模块主动终止 Tela 进程

- `ui/server.py` `/api/stop`：`job["proc"].kill()`。
- `ui/refjob.py` 退出时：遍历 `JOBS` 的 proc 并 `kill()`。
- 三套长视频 `stop_server()`：`p.kill()`；`ensure_server()` 配置变化时也先 `stop_server()`；超时分支 `p.kill()`。
- 三套长视频 `_make_job()`/`adopt()`：Windows Job Object `KILL_ON_JOB_CLOSE`，主进程退出时连带杀掉子进程。

### 是否存在多个模块访问相同输出目录或状态文件

- 三套长视频共用 8770 端口，但各自工作目录不同：`long/`、`long2/`、`long3/`，状态文件与配置各自独立。
- `outputs/` 为共享输出目录：主控制台写 `tela_*.mp4/png`，refjob 写 `ref_*.mp4` 与 `ref_long_*.mp4`，互不覆盖（文件名前缀不同）。
- `logs/` 为共享日志目录，任务 ID 作为文件名，互不覆盖。
