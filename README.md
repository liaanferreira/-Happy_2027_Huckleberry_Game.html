<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Happy 2027 - I'm Your Huckleberry</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body { background: #07050a; color: #ffd166; font-family: monospace; height: 100vh; overflow: hidden; user-select: none; }
    canvas { position: fixed; inset: 0; width: 100%; height: 100%; display: block; image-rendering: pixelated; }
    .hud { position: fixed; top: 12px; left: 50%; transform: translateX(-50%); z-index: 10; background: rgba(15,10,8,0.85); border: 2px solid #d4af37; padding: 6px 12px; font-size: 11px; text-align: center; width: 90%; max-width: 380px; pointer-events: none; }
    .bar { position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%); z-index: 10; display: flex; gap: 8px; }
    button { background: #24150e; color: #ffd166; border: 2px solid #d4af37; padding: 9px 12px; font-family: monospace; font-weight: bold; font-size: 11px; }
  </style>
</head>
<body>
  <div class="hud">TAP SKY FOR FIREWORKS • TAP DOC TO TIP HAT</div>
  <canvas id="c"></canvas>
  <div class="bar">
    <button id="b1">TIP HAT</button>
    <button id="b2">SALVO</button>
    <button id="b3">SOUND: ON</button>
  </div>
  <script>
    const c = document.getElementById("c"), x = c.getContext("2d");
    let W = 0, H = 0, snd = true, ac = null;
    function sz() { W = c.width = window.innerWidth; H = c.height = window.innerHeight; x.imageSmoothingEnabled = false; }
    window.addEventListener("resize", sz); sz();

    function beep(f, d, t) {
      if (!snd) return;
      if (!ac) { const A = window.AudioContext || window.webkitAudioContext; if (A) ac = new A(); }
      if (!ac) return;
      if (ac.state === "suspended") ac.resume();
      const n = ac.currentTime, o = ac.createOscillator(), g = ac.createGain();
      o.type = t; o.frequency.setValueAtTime(f, n);
      if (t === "sawtooth") o.frequency.exponentialRampToValueAtTime(28, n + d);
      g.gain.setValueAtTime(0.12, n); g.gain.exponentialRampToValueAtTime(0.001, n + d);
      o.connect(g); g.connect(ac.destination); o.start(n); o.stop(n + d);
    }

    const cols = ["#ffd166","#ff595e","#4ecdc4","#ffca3a","#ff924c","#ffffff","#c77dff"];
    const rk = [], sp = [];
    const st = Array.from({length: 60}, () => ({x: Math.random(), y: Math.random() * 0.65, s: Math.random() > 0.7 ? 3 : 2, p: Math.random() * 6}));

    function boom(bx, by, bc) {
      beep(140, 0.32, "sawtooth");
      for (let i = 0; i < 55; i++) {
        const a = Math.random() * Math.PI * 2, v = 1.5 + Math.random() * 5.5;
        sp.push({x: bx, y: by, vx: Math.cos(a)*v, vy: Math.sin(a)*v, c: Math.random() > 0.25 ? bc : cols[Math.floor(Math.random()*cols.length)], l: 1});
      }
    }

    function shoot(tx, ty) {
      const sx = W * (0.2 + Math.random() * 0.6), sy = H - 70;
      tx = tx ?? W * (0.15 + Math.random() * 0.7); ty = ty ?? H * (0.15 + Math.random() * 0.3);
      const a = Math.atan2(ty - sy, tx - sx), v = 9;
      rk.push({x: sx, y: sy, tx, ty, vx: Math.cos(a)*v, vy: Math.sin(a)*v, c: cols[Math.floor(Math.random()*cols.length)]});
    }

    function salvo() { for (let i = 0; i < 5; i++) setTimeout(() => shoot(W*(0.15+i*0.17), H*(0.18+(i%2)*0.08)), i*130); }

    const line = "I'm your huckleberry.";
    let idx = 0, tip = 0, talk = 0, tk = 0;
    function act() { tip = 95; talk = 100; idx = 0; shoot(W*0.25, H*0.22); shoot(W*0.75, H*0.22); }

    const map = [
      ".....HHHHHH.....","....HHHHHHHH....","....BBBBBBBB....","..HHHHHHHHHHHH..",
      "....SSSSSSSS....","....SHSSSSHS....","....SSSSSSSS....",".....MMMMMM.....",
      "......SSSS......",".....WWWWWW.....","....VVWTTWVV....","...HVVWWWWVVH...",
      "..HHVVWGGWVVHH..","..HHVVWWWWVVHH..","..HHVVVVVVVVHH..","..SSHHHHHHHHSS..",
      "....HHHHHHHH....","....HHH..HHH....","....HHH..HHH....","....HHH..HHH....",
      "....HHH..HHH....","...HHHH..HHHH..."
    ];
    const pal = {H:"#171412",B:"#8c6239",S:"#f1c29b",M:"#4a2c18",W:"#f7f3e8",T:"#b8292f",V:"#332a26",G:"#d4af37",O:"#000",K:"#5c3a21"};

    function drawDoc(cx, gy, sc, isTip, mOpen, bob) {
      const ox = Math.round(cx - 8*sc), oy = Math.round(gy - 22*sc + bob);
      const lift = isTip ? Math.round(Math.sin(Math.min(1, (95 - tip)/15) * Math.PI/2) * 3.5 * sc) : 0;
      const tilt = isTip ? Math.round(-2.5 * sc) : 0;

      // Hair visible when hat lifts
      if (isTip) {
        x.fillStyle = pal.K;
        x.fillRect(ox + 4*sc, oy + 2*sc, 8*sc, 2*sc);
      }

      for (let r = 0; r < 22; r++) {
        for (let col = 0; col < 16; col++) {
          let ch = map[r][col]; if (ch === ".") continue;
          if (r === 8 && (col === 7 || col === 8) && mOpen) ch = "O";
          if (isTip && r === 15 && (col === 1 || col === 2 || col === 3)) continue;

          let dx = ox + col*sc, dy = oy + r*sc;
          if (r <= 3) { dx += tilt; dy -= lift; }
          x.fillStyle = pal[ch]; x.fillRect(dx, dy, sc, sc);
        }
      }
      // Raised arm grabbing hat brim
      if (isTip) {
        x.fillStyle = pal.H;
        x.fillRect(ox + 1*sc, oy + 5*sc, 2*sc, 7*sc);
        x.fillStyle = pal.S;
        x.fillRect(ox + 1*sc + tilt, oy + 3*sc - lift, 2*sc, 2*sc);
      }
    }

    c.addEventListener("click", (e) => {
      if (Math.hypot(e.clientX - W/2, e.clientY - (H - 140)) < 90) act();
      else shoot(e.clientX, e.clientY);
    });
    document.getElementById("b1").onclick = act;
    document.getElementById("b2").onclick = salvo;
    document.getElementById("b3").onclick = (e) => { snd = !snd; e.target.textContent = snd ? "SOUND: ON" : "SOUND: OFF"; };

    function loop() {
      tk++;
      x.fillStyle = "#0b0712"; x.fillRect(0, 0, W, H);
      for (const s of st) {
        x.fillStyle = `rgba(255,244,214,${(0.4+0.6*Math.abs(Math.sin(tk*0.04+s.p))).toFixed(2)})`;
        x.fillRect(Math.round(s.x*W), Math.round(s.y*H), s.s, s.s);
      }
      if (tk % 45 === 0) shoot();
      for (let i = rk.length - 1; i >= 0; i--) {
        const r = rk[i]; r.x += r.vx; r.y += r.vy;
        x.fillStyle = r.c; x.fillRect(r.x, r.y, 4, 4);
        if (Math.hypot(r.tx - r.x, r.ty - r.y) < 16 || r.y <= r.ty) { boom(r.x, r.y, r.c); rk.splice(i, 1); }
      }
      for (let i = sp.length - 1; i >= 0; i--) {
        const p = sp[i]; p.vx *= 0.97; p.vy = p.vy * 0.97 + 0.08; p.x += p.vx; p.y += p.vy; p.l -= 0.016;
        if (p.l <= 0) sp.splice(i, 1);
        else { x.globalAlpha = p.l; x.fillStyle = p.c; x.fillRect(p.x, p.y, 4, 4); x.globalAlpha = 1; }
      }

      x.textAlign = "center";
      x.fillStyle = "#d4af37"; x.font = "bold 12px monospace"; x.fillText("★ TOMBSTONE SALUTES 2027 ★", W/2, 74);
      x.fillStyle = "#ffd166"; x.font = "bold 36px monospace"; x.fillText("HAPPY 2027!", W/2, 112);

      const gy = H - 72;
      x.fillStyle = "#1b110b"; x.fillRect(0, gy, W, H - gy);
      x.fillStyle = "#4a2e1b"; x.fillRect(0, gy, W, 8);

      if (tip > 0) tip--; if (talk > 0) talk--;
      if (idx < line.length && tk % 3 === 0) { idx++; beep(480 + (idx%4)*50, 0.04, "square"); }
      else if (tk % 260 === 0) act();

      const sc = Math.max(5, Math.min(7, Math.floor(W / 75)));
      drawDoc(W/2, gy, sc, tip > 0, talk > 0 && Math.floor(tk/5)%2 === 0, Math.sin(tk*0.1)*2);

      const bw = Math.min(W - 28, 280), bh = 46, bx = Math.round(W/2 - bw/2), by = Math.round(gy - 25*sc - bh - 16);
      x.fillStyle = "#fff8e7"; x.fillRect(bx, by, bw, bh);
      x.strokeStyle = "#2b190e"; x.lineWidth = 3; x.strokeRect(bx, by, bw, bh);
      x.fillStyle = "#1c1008"; x.font = "bold 15px monospace"; x.fillText('"' + line.slice(0, idx) + '"', W/2, by + 28);

      x.fillStyle = "#ffd166"; x.font = "bold 12px monospace"; x.fillText("DOC HOLLIDAY (VAL KILMER)", W/2, gy + 24);
      requestAnimationFrame(loop);
    }
    setTimeout(() => { salvo(); act(); }, 250);
    loop();
  </script>
</body>
</html>
