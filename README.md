# ELEC290COMM.github.io
Webpage to control automated blinds
<!doctype html>
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Blinds BLE Remote</title>
<style>
  body { font-family: system-ui; margin: 1.2rem; }
  button, input { font-size: 1.1rem; }
  #pos { font-weight: 700; }
</style>

<h2>Blinds BLE Remote</h2>
<div>Status: <span id="st">disconnected</span></div><br>
<button id="btn">Connect</button>
<button onclick="send('open')">Open</button>
<button onclick="send('close')">Close</button>
<button onclick="send('stop')">Stop</button>
<br><br>
<input id="s" type="range" min="0" max="100" value="0" oninput="v.textContent=this.value">
<span id="v">0</span>% <button onclick="setPos()">Set</button>
<p>Position: <span id="pos">--</span>%</p>

<script>
const SVC = '19b10000-e8f2-537e-4f6c-d104768a1214';
const CMD = '19b10001-e8f2-537e-4f6c-d104768a1214';
const POS = '19b10002-e8f2-537e-4f6c-d104768a1214';
let device, server, cmdChar, posChar;

async function connect() {
  try {
    device = await navigator.bluetooth.requestDevice({
      filters: [{ namePrefix: 'Blinds-BLE' }],
      optionalServices: [SVC]
    });
    document.getElementById('st').textContent = 'connecting...';
    server = await device.gatt.connect();
    const svc = await server.getPrimaryService(SVC);
    cmdChar = await svc.getCharacteristic(CMD);
    posChar = await svc.getCharacteristic(POS);
    await posChar.startNotifications();
    posChar.addEventListener('characteristicvaluechanged', e => {
      const txt = new TextDecoder().decode(e.target.value);
      document.getElementById('pos').textContent = txt;
    });
    document.getElementById('st').textContent = 'connected';
  } catch (e) {
    console.error(e);
    document.getElementById('st').textContent = 'error';
  }
}
async function send(txt) {
  if (!cmdChar) return;
  await cmdChar.writeValue(new TextEncoder().encode(txt));
}
function setPos() {
  const v = document.getElementById('s').value;
  send('set:'+v);
}
document.getElementById('btn').onclick = connect;
</script>
