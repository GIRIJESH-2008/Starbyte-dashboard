# DOOT Dashboard (Team STARBYTE, HW5)

Single static file: `index.html`. No build step, no dependencies.

- Opens in **demo mode** automatically (simulated lander + orbiter) so anyone with the link sees it working.
- Click **Connect** for each ESP32 (Chrome / Edge on a laptop, over USB). Demo stops and live data takes over.
- Web Serial needs HTTPS or localhost. Vercel links are HTTPS, so it works.

## Serial protocol (115200 baud, one JSON object per line, `\n` terminated)

Either ESP32 may send any event; the dashboard doesn't care which port it came from.
Non-JSON lines are shown in the event log as debug text.

### Orbiter (ESP32 #2) prints
```
{"ev":"pos","angle":78}                              every ~500 ms (servo angle 0-180, always)
{"ev":"beacon","angle":78,"map":"0x00003FFF"}        ~every 500 ms, ONLY while angle is 60-120. map = 32-bit chunk map (bit i = chunk i received)
{"ev":"rx","seq":12,"pri":3,"chunk":12,"data":"<256 hex chars>"}   packet accepted (data optional: 128 bytes of the image chunk)
{"ev":"rx","seq":5,"pri":2,"part":"1/2"}             thumbnail packet
{"ev":"ack","seq":12}                                ACK sent
{"ev":"drop","seq":13,"pri":3,"chunk":13}            packet discarded by chaos knob
{"ev":"chaos","pct":40}                              knob/potentiometer changed
{"ev":"stats","rx":31,"drops":9,"retries":9,"acks":31}   optional, overrides counters
```
Link is shown UP while a beacon was seen in the last 2 s (matches the spec).

### Lander (ESP32 #1) prints
```
{"ev":"sensor","ax":0.01,"ay":0.02,"az":0.99,"temp":-62.1,"pres":7.48,"lux":5278,"bat":91}   ax/ay/az in g (MPU6050), every ~500 ms
{"ev":"queue","p0":0,"p1":2,"p2":0,"p3":18}          pending items per ORIGINAL priority
{"ev":"tx","seq":13,"pri":3,"chunk":13,"try":1}
{"ev":"retry","n":1,"seq":13,"pri":3,"chunk":13}     resend after 150 ms with no ACK
{"ev":"giveup","seq":13,"pri":3,"chunk":13}          3 resends failed, kept in flash
{"ev":"age","from":3,"to":2}                         priority aging after 3 windows
{"ev":"quake","mag":1.4}                             MPU6050 threshold crossed
{"ev":"plan","decision":"thumbnail first"}           optional, overrides the dashboard's planner text
{"ev":"restore","n":7}                               after reboot: n items reloaded from LittleFS
{"ev":"log","msg":"any text"}
```

### Commands the dashboard sends (optional to implement)
```
to orbiter: {"cmd":"chaos","pct":40}
to lander : {"cmd":"quake"}   {"cmd":"powercut"}
```

### Arduino example
```cpp
Serial.printf("{\"ev\":\"beacon\",\"angle\":%d,\"map\":\"0x%08X\"}\n", angle, chunkMap);
```

## Deploy
```
git init && git add . && git commit -m "dashboard"
# create repo on GitHub, push, then import it on vercel.com/new (Framework: Other, no build command)
```
