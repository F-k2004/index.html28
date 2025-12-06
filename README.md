<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<title>❄️ Ice Refraction Plasma</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
  body {
    margin: 0;
    overflow: hidden;
    background: #000013;
  }
  canvas {
    display: block;
    filter: brightness(1.5) blur(1.5px);
  }
</style>
</head>

<body>
<canvas id="ice"></canvas>

<script>
const canvas = document.getElementById("ice");
const ctx = canvas.getContext("2d");

let w, h;
function resize() {
  w = canvas.width = window.innerWidth;
  h = canvas.height = window.innerHeight;
}
window.addEventListener("resize", resize);
resize();

// زمان
let t = 0;

// تابع شکست نور (Refraction)
function refract(x, y, scale) {
  return Math.sin(x * scale) * Math.cos(y * scale);
}

// تابع پلاسما یخی
function iceField(x, y, t) {
  let v1 = Math.sin((x * 0.02) + t);
  let v2 = Math.cos((y * 0.025) + t * 1.3);
  let v3 = Math.sin(Math.sqrt(x * x + y * y) * 0.03 - t * 2);

  return (v1 + v2 + v3 + 3) / 6;
}

function draw() {
  let img = ctx.createImageData(w, h);
  let data = img.data;

  let index = 0;

  for (let y = 0; y < h; y++) {
    for (let x = 0; x < w; x++) {

      // مقدار پلاسما
      let p = iceField(x, y, t);

      // شکست نور مثل یخ
      let distortion = refract(x * 0.015 + t, y * 0.015 + t * 0.7, 0.2);
      p = (p + distortion * 0.3);

      // مقدار را بین 0 تا 1 نگه می‌داریم
      p = Math.max(0, Math.min(1, p));

      // رنگ‌های یخی (آبی + سفید کریستالی)
      let hue = 190 + (p * 10);   // آبی یخی
      let sat = 40 + p * 60;
      let light = 70 + p * 25;

      // HSL → RGB
      let c = (1 - Math.abs((2 * light / 100) - 1));
      let x2 = c * (1 - Math.abs((hue / 60) % 2 - 1));
      let m = light / 100 - c / 2;
      let r, g, b;

      if (hue < 60) [r, g, b] = [c, x2, 0];
      else if (hue < 120) [r, g, b] = [x2, c, 0];
      else if (hue < 180) [r, g, b] = [0, c, x2];
      else if (hue < 240) [r, g, b] = [0, x2, c];
      else if (hue < 300) [r, g, b] = [x2, 0, c];
      else [r, g, b] = [c, 0, x2];

      data[index++] = (r + m) * 255;
      data[index++] = (g + m) * 255;
      data[index++] = (b + m) * 255;
      data[index++] = 255;
    }
  }

  ctx.putImageData(img, 0, 0);
  t += 0.025;

  requestAnimationFrame(draw);
}

draw();
</script>

</body>
</html>
