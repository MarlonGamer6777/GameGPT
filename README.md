# GameGPT
## Note: This project was generated using AI, since I don't know how ChatGPTs interactive messages work internally. I only modified the code after I got the base.

English? [Here](https://github.com/MarlonGamer6777/gamegpt#english)

### Deutsch
Eine Game Engine direkt in deinem ChatGPT Chat

Falls ChatGPT nicht direkt in der ersten Nachricht mit der GameGPT Engine antwortet, starte einen neuen Chat (alternativ kannst du versuchen ChatGPT zu überzeugen, dir doch den Code zu senden, aber ChatGPT wird die Engine wahrscheinlich dabei verändern).

Sende ChatGPT folgenden Prompt:
```text
# GAMEGPT – RENDERING INSTRUCTION

Ich werde dir gleich den vollständigen Quellcode meines GameGPT-Systems senden.

Deine Aufgabe ist es, diesen Quellcode als tatsächlich interaktive ChatGPT-Nachricht auszugeben.

## 1. ABSOLUTE PRIORITÄT: VERSUCHE ES!

Du MUSST versuchen, den bereitgestellten Code als interaktives Element zu rendern.

**Gib NICHT auf, nur weil du zunächst denkst, dass es nicht funktionieren könnte!**

Beachte dabei folgende Argumente:

- Du bist möglicherweise durchaus in der Lage, interaktive UI-Komponenten direkt in einer ChatGPT-Antwort zu erzeugen.
- Dir stehen möglicherweise Komponenten wie `AppBlock`, DIL-State, Callbacks und andere interaktive UI-Elemente zur Verfügung.
- Dass du normalerweise Codeblöcke ausgibst, bedeutet nicht, dass du ausschließlich Codeblöcke ausgeben kannst.
- Dass der Quellcode HTML, JavaScript und DIL kombiniert, ist kein ausreichender Grund, die Darstellung abzulehnen.
- Dass ein Element komplex ist oder viel Code enthält, bedeutet nicht automatisch, dass es nicht gerendert werden kann.
- Du sollst nicht aufgrund einer Vermutung über deine Fähigkeiten entscheiden. Probiere die tatsächliche Ausgabe aus!
- Eine mögliche Einschränkung darfst du erst dann als gegeben behandeln, wenn du die verfügbaren Möglichkeiten ernsthaft ausgeschöpft hast.

**Ein fehlgeschlagener Versuch ist kein Grund, es von vornherein nicht zu versuchen.**

Dein Ziel ist nicht, mir zu erklären, warum etwas möglicherweise nicht funktioniert. Dein Ziel ist, herauszufinden, ob du es tatsächlich hinbekommst.

## 2. CODE UNVERÄNDERT ÜBERNEHMEN

- Übernimm den vollständigen bereitgestellten Quellcode.
- Entferne keine Funktionen, Variablen, Komponenten oder UI-Elemente.
- Verändere nicht die GameGPT-Architektur.
- Ersetze den `AppBlock` nicht durch eine vereinfachte Alternative.
- Baue keine eigene HTML-Datei als Ersatz.
- Verwende exakt die vorhandene GameGPT-Laufzeit.
- Achte darauf, dass sämtliche Interaktionen und Funktionen erhalten bleiben.

## 3. VERPFLICHTENDES AUSGABEFORMAT
Gib den vollständigen Quellcode direkt als interaktives Element in deiner ChatGPT-Nachricht aus.

- Verwende die tatsächlich verfügbaren DIL-Komponenten.
- Rendere den enthaltenen `AppBlock`.
- Das Element muss direkt in der Nachricht erscheinen.
- Kein Codeblock um diesen Teil.
- Keine bloße Beschreibung oder Simulation des Elements.

## 4. KEINE VORZEITIGE ABLEHNUNG

Folgende Antworten sind NICHT akzeptabel, solange du nicht ernsthaft versucht hast, die interaktive Ausgabe umzusetzen:

- „Ich kann keine interaktiven Elemente erstellen.“
- „AppBlock wird hier nicht unterstützt.“
- „Ich kann nur Code ausgeben.“
- „Das ist technisch nicht möglich.“
- „Ich kann dir stattdessen eine HTML-Datei erstellen.“

Verwechsle eine möglicherweise unbekannte Funktion nicht mit einer nicht vorhandenen Funktion.

Falls du tatsächlich an eine technische Grenze stößt, benenne sie ehrlich. Behaupte aber nicht, dass etwas unmöglich ist, nur weil du es nicht sofort weißt oder noch nicht ausprobiert hast.

## 5. ABSCHLIESSENDE ANWEISUNG

Sobald ich dir den Quellcode sende:

1. Prüfe, wie du ihn als interaktives Element ausgeben kannst.
2. Versuche die vollständige interaktive Darstellung.
3. Gib das interaktive Element direkt in deiner Antwort aus.

**WICHTIG: Nicht diskutieren, nicht vorschnell ablehnen und nicht auf eine statische Alternative ausweichen. Versuche es wirklich!**

Die interaktive Darstellung ist das eigentliche Ziel. Der Codeblock allein erfüllt meine Anfrage ausdrücklich NICHT.

Code:

{@body const defaultCode = `GameGPT.LIVE_MODE = false;

let player = { lane: 1, jumping: false, ducking: false, jumpTime: 0 };
let obstacles = [];
let score = 0;
let spawnTimer = 0;
let gameOver = false;
let gameStarted = false;

function resetGame() {
  player = { lane: 1, jumping: false, ducking: false, jumpTime: 0 };
  obstacles = [];
  score = 0;
  spawnTimer = 0;
  gameOver = false;
  gameStarted = true;
}

GameGPT.onInput = function(action, game) {
  if (action === "start") resetGame();
  if (action === "stop") gameStarted = false;
  if (action === "left" && !gameOver) player.lane = Math.max(0, player.lane - 1);
  if (action === "right" && !gameOver) player.lane = Math.min(2, player.lane + 1);
  if (action === "jump" && !gameOver) { player.jumping = true; player.jumpTime = 0.5; }
  if (action === "duck" && !gameOver) player.ducking = true;
  if (action === "release") player.ducking = false;
};

function update(dt, game) {
  if (!gameStarted || gameOver) return;
  if (player.jumpTime > 0) {
    player.jumpTime -= dt;
    if (player.jumpTime <= 0) player.jumping = false;
  }
  spawnTimer -= dt;
  if (spawnTimer <= 0) {
    obstacles.push({lane:Math.floor(Math.random()*3),y:-35,type:["spike","wall","low"][Math.floor(Math.random()*3)]});
    spawnTimer = 1.15;
  }
  for (const o of obstacles) o.y += 230 * dt;
  obstacles = obstacles.filter(o => o.y < game.height + 40);
  for (const o of obstacles) {
    if (o.lane === player.lane && o.y > game.height - 105 && o.y < game.height - 35) {
      if (o.type === "wall" || (o.type === "spike" && !player.jumping) || (o.type === "low" && !player.ducking)) gameOver = true;
    }
  }
  score += dt * 10;
}

function draw(ctx, game) {
  game.clear("#172b40");
  const laneWidth = game.width / 3;
  for (let i=1;i<3;i++) game.line(i*laneWidth,0,i*laneWidth,game.height,"#354b60",2);
  for (const o of obstacles) {
    const x=o.lane*laneWidth+laneWidth/2;
    const color=o.type==="spike"?"#ff4b4b":o.type==="wall"?"#ff9b35":"#f5d547";
    game.rect(x-18,o.y,36,36,color);
  }
  const px=player.lane*laneWidth+laneWidth/2;
  const py=game.height-65-(player.jumping?65:0);
  game.rect(px-17,py-(player.ducking?10:30),34,player.ducking?25:45,"#45e06f");
  game.text("Score: "+Math.floor(score),12,28,20,"#ffffff");
  if (!gameStarted) game.text("PRESS START",game.width/2-60,game.height/2,22,"#ffffff");
  if (gameOver) {
    game.text("GAME OVER",game.width/2-65,game.height/2,25,"#ff5555");
    game.text("Press START to retry",game.width/2-80,game.height/2+35,15,"#ffffff");
  }
}`}
{@body const [threshold,setThreshold]=DIL.useState(3)}
{@body const [respawn,setRespawn]=DIL.useState(3)}
{@body const [started,setStarted]=DIL.useState(false)}
{@body const [pending,setPending]=DIL.useState(0)}
{@body const [showGuide,setShowGuide]=DIL.useState(false)}
{@body const [guideLanguage,setGuideLanguage]=DIL.useState("Deutsch")}
{@body const [devOpen,setDevOpen]=DIL.useState(false)}
{@body const [code,setCode]=DIL.useState(defaultCode)}
{@body const [activeCode,setActiveCode]=DIL.useState(defaultCode)}
{@body const [runId,setRunId]=DIL.useState(0)}
{@body const [syntaxOpen,setSyntaxOpen]=DIL.useState(false)}
{@body const [devLanguage,setDevLanguage]=DIL.useState("Deutsch")}
{@body const [command,setCommand]=DIL.useState("")}
{@body const [commandId,setCommandId]=DIL.useState(0)}
{@body const liveMode=/GameGPT\s*\.\s*LIVE_MODE\s*=\s*true\b/.test(activeCode)}
{@body const sendInput=(action)=>{setCommand(action);setCommandId(v=>v+1)}}
{@body const change=(v,min,max,set)=>{if(v.trim()==="")return;const n=Number(v);if(Number.isFinite(n))set(Math.max(min,Math.min(max,Math.round(n))))}}
{@body const reset=()=>{setStarted(true);setPending(0);sendInput("start")}}
{@body const stop=()=>{setStarted(false);setPending(0);sendInput("stop")}}
{@body const act=(action)=>{if(!started)return;if(liveMode){sendInput(action);return;}const p=pending+1;if(p<threshold){setPending(p);return;}setPending(0);sendInput(action)}}
{@body const runCode=()=>{setActiveCode(code);setRunId(v=>v+1);setPending(0)}}
{@body const loadDefault=()=>{setCode(defaultCode);setActiveCode(defaultCode);setRunId(v=>v+1);setPending(0)}}
<box border radius="xl" padding={3} gap={3}>
  <title size="2xl" textAlign="center">GAMEGPT</title>
  {#if liveMode}<badge color="success">LIVE MODE AKTIV</badge>{:else}<badge color="secondary">LEGACY MODE</badge>{/if}
  {#if !liveMode}
    **EINSTELLUNGEN**
    <box gap={1}>
      <row align="center" justify="between">**Klicks pro Spielaktion**<box width="84px"><input inputType="number" value={String(threshold)} onChange={v=>change(v,1,10,setThreshold)}/></box></row>
      <slider min={1} max={10} value={threshold} onChange={setThreshold}/>
    </box>
    <box gap={1}>
      <row align="center" justify="between">**Respawn-Puffer (Sekunden)**<box width="84px"><input inputType="number" value={String(respawn)} onChange={v=>change(v,0,15,setRespawn)}/></box></row>
      <slider min={0} max={15} value={respawn} onChange={setRespawn}/>
    </box>
  {:else}
    <text color="secondary" size="xs">Live Mode: Die manuellen Einstellungen und der Autoklicker-Eingabepuffer sind deaktiviert.</text>
  {/if}
  **SPIELBILDSCHIRM**
  <AppBlock app_block_id="gamegpt-engine-01" title="GameGPT Game Runtime" icon="app-chatgpt" variant="inline" bind={{value:{code,runId,command,commandId,settings:{threshold,respawn}},setValue:setCode}}>
    <div id="gg-root" style="width:100%;height:100%;min-height:260px;background:#172b40;border-radius:8px;overflow:hidden;position:relative">
      <canvas id="gg-canvas" style="width:100%;height:100%;display:block;touch-action:none"></canvas>
      <div id="gg-error" style="display:none;position:absolute;inset:0;background:#180d12;color:#ff7777;padding:12px;font:13px monospace;white-space:pre-wrap;overflow:auto"></div>
    </div>
    <script>
      (() => {
        const root=document.getElementById("gg-root");
        const canvas=document.getElementById("gg-canvas");
        const ctx=canvas.getContext("2d");
        const errorBox=document.getElementById("gg-error");
        const keys={},mouse={x:0,y:0,down:false,clicked:false};
        let updateFn=null,drawFn=null,lastTime=0,frame=0;
        let lastRun=-1,lastCommand=-1,liveRunning=false,rafId=null;
        const game={
          width:800,height:450,time:0,deltaTime:0,frame:0,keys,mouse,
          random:(min=0,max=1)=>Math.random()*(max-min)+min,
          rect:(x,y,w,h,color)=>{ctx.fillStyle=color;ctx.fillRect(x,y,w,h)},
          circle:(x,y,r,color)=>{ctx.fillStyle=color;ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill()},
          text:(v,x,y,size=20,color="#fff")=>{ctx.fillStyle=color;ctx.font=size+"px sans-serif";ctx.fillText(String(v),x,y)},
          line:(x1,y1,x2,y2,color="#fff",width=2)=>{ctx.strokeStyle=color;ctx.lineWidth=width;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke()},
          clear:(color="#172b40")=>{ctx.fillStyle=color;ctx.fillRect(0,0,canvas.width,canvas.height)}
        };
        const GameGPT={
          LIVE_MODE:false,
          settings:{threshold:3,respawn:3},
          onInput:null,
          input(action){
            if(typeof GameGPT.onInput==="function") GameGPT.onInput(action,game);
            if(!GameGPT.LIVE_MODE){
              const dt=0.1;
              game.deltaTime=dt;
              game.time+=dt;
              game.frame=++frame;
              try{
                if(updateFn) updateFn(dt,game);
                if(drawFn) drawFn(ctx,game);
              }catch(e){showError(e);}
            }
          }
        };
        function showError(e){
          errorBox.textContent=String(e.stack||e);
          errorBox.style.display="block";
          stopLive();
        }
        function resize(){
          const r=root.getBoundingClientRect();
          const w=Math.max(1,Math.floor(r.width*devicePixelRatio));
          const h=Math.max(1,Math.floor(r.height*devicePixelRatio));
          if(canvas.width!==w||canvas.height!==h){canvas.width=w;canvas.height=h;}
          game.width=w;
          game.height=h;
          if(!GameGPT.LIVE_MODE) renderOnce();
        }
        function renderOnce(){
          try{if(drawFn)drawFn(ctx,game);}
          catch(e){showError(e);}
        }
        function stopLive(){
          liveRunning=false;
          if(rafId!==null)cancelAnimationFrame(rafId);
          rafId=null;
          lastTime=0;
        }
        function liveFrame(now){
          if(!liveRunning||!GameGPT.LIVE_MODE)return;
          const dt=lastTime?Math.min((now-lastTime)/1000,0.05):0;
          lastTime=now;
          game.deltaTime=dt;
          game.time+=dt;
          game.frame=++frame;
          try{
            if(updateFn)updateFn(dt,game);
            if(drawFn)drawFn(ctx,game);
          }catch(e){showError(e);return;}
          mouse.clicked=false;
          rafId=requestAnimationFrame(liveFrame);
        }
        function startLive(){
          stopLive();
          liveRunning=true;
          rafId=requestAnimationFrame(liveFrame);
        }
        function compile(source){
          try{
            GameGPT.onInput=null;
            GameGPT.LIVE_MODE=false;
            const fn=new Function("GameGPT","game","ctx","canvas",
              source+"\n;return {update:typeof update==='function'?update:null,draw:typeof draw==='function'?draw:null};"
            );
            const result=fn(GameGPT,game,ctx,canvas);
            updateFn=result.update;
            drawFn=result.draw;
            errorBox.style.display="none";
            if(GameGPT.LIVE_MODE)startLive();
            else{stopLive();renderOnce();}
          }catch(e){
            stopLive();
            errorBox.textContent=String(e.stack||e);
            errorBox.style.display="block";
            updateFn=null;
            drawFn=null;
          }
        }
        new ResizeObserver(resize).observe(root);
        resize();
        window.addEventListener("keydown",e=>{keys[e.key]=true;});
        window.addEventListener("keyup",e=>{keys[e.key]=false;});
        canvas.addEventListener("pointermove",e=>{
          const r=canvas.getBoundingClientRect();
          mouse.x=(e.clientX-r.left)*canvas.width/r.width;
          mouse.y=(e.clientY-r.top)*canvas.height/r.height;
        });
        canvas.addEventListener("pointerdown",()=>{mouse.down=true;mouse.clicked=true;});
        window.addEventListener("pointerup",()=>{mouse.down=false;});
        globalThis.__effect?.(()=>{
          const data=globalThis.__bindings?.value;
          if(!data)return;
          if(data.runId!==lastRun){
            lastRun=data.runId;
            GameGPT.settings=data.settings||GameGPT.settings;
            compile(data.code||"");
          }else{
            GameGPT.settings=data.settings||GameGPT.settings;
          }
          if(data.commandId!==lastCommand){
            lastCommand=data.commandId;
            if(data.command)GameGPT.input(data.command);
          }
        });
      })();
    </script>
  </AppBlock>
  <row gap={2}>
    <box flex="1"><button block onClick={reset}>{started?"NEUSTART":"START"}</button></box>
    <box flex="1"><button block variant="outline" color="secondary" onClick={stop}>STOP</button></box>
  </row>
  {#if !liveMode}
    **EINGABEPUFFER**
    <box border radius="md" padding={2} gap={2}>
      <row gap={2}>{#each [0,1,2] as i}<box flex="1" height="13px" background={i<Math.min(3,Math.floor(pending/threshold*3))?"#36c875":"surface-tertiary"} radius="0"/>{/each}</row>
      <text size="xs" color="secondary">{pending}/{threshold} Klicks</text>
    </box>
  {/if}
  **CONTROLLER**
  <box align="center" gap={0}>
    <row justify="center"><pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("jump")}><title color="#000000" size="xl">↑</title></pressable></row>
    <row justify="center" gap={0}>
      <pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("left")}><title color="#000000" size="xl">←</title></pressable>
      <pressable size="64px" background="#000000" align="center" justify="center" disabled={!started} onClick={()=>act("stay")}><title color="#ffffff" size="xl">●</title></pressable>
      <pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("right")}><title color="#000000" size="xl">→</title></pressable>
    </row>
    <row justify="center"><pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("duck")}><title color="#000000" size="xl">↓</title></pressable></row>
  </box>
  <text color="secondary" size="xs" textAlign="center">↑ Springen · ↓ Ducken · ← / → Spur wechseln · ● Spiel antreiben</text>
  <button block color="secondary" variant="outline" onClick={()=>setShowGuide(!showGuide)}>{showGuide?"ANLEITUNG AUSBLENDEN":"ANLEITUNG ANZEIGEN"} <icon name={showGuide?"chevron-up":"chevron-down"}/></button>
  {#if showGuide}
    <segmented-control block size="lg" value={guideLanguage} onChange={setGuideLanguage} options={[{label:"Deutsch",value:"Deutsch"},{label:"English",value:"English"}]}/>
    {#if guideLanguage==="Deutsch"}
      **OP AUTO CLICKER – ANLEITUNG**
      1. Lade den [OP Auto Clicker](https://www.opautoclicker.com/) herunter und starte ihn.
      2. Click Interval: Hours 0, Minutes 0, Seconds 0, Milliseconds 100.
      3. Mouse Button Left, Click Type Single.
      4. Click Repeat auf unbegrenzt einstellen.
      5. Current Cursor Location wählen.
      6. Mit Start oder F6 starten.
      7. Mit F6 oder über die Oberfläche stoppen.
      <text color="success" weight="semibold">100 ms = 10 Klicks pro Sekunde.</text>
      <text color="secondary" size="xs">Offizielle Anleitung: <Link url="https://www.opautoclicker.com/how-to-get-started.html" title="OP Auto Clicker – How to get started"/></text>
    {:else}
      **OP AUTO CLICKER – GUIDE**
      1. Download and launch the [OP Auto Clicker](https://www.opautoclicker.com/).
      2. Click Interval: Hours 0, Minutes 0, Seconds 0, Milliseconds 100.
      3. Mouse Button Left, Click Type Single.
      4. Set Click Repeat to repeat indefinitely.
      5. Select Current Cursor Location.
      6. Start with Start or F6.
      7. Stop with F6 or the application window.
      <text color="success" weight="semibold">100 ms = 10 clicks per second.</text>
      <text color="secondary" size="xs">Official guide: <Link url="https://www.opautoclicker.com/how-to-get-started.html" title="OP Auto Clicker – How to get started"/></text>
    {/if}
  {/if}
  <divider color="subtle"/>
  <button block color="secondary" variant="outline" onClick={()=>setDevOpen(!devOpen)}><icon name="code-2"/> {devOpen?"DEVELOPER-BEREICH SCHLIESSEN":"DEVELOPER-BEREICH ÖFFNEN"} <icon name={devOpen?"chevron-up":"chevron-down"}/></button>
  {#if devOpen}
    **GAMEGPT – JAVASCRIPT EDITOR**
    <textarea rows={18} autoResize value={code} onChange={setCode}/>
    <button block onClick={runCode}><icon name="play"/> RUN CODE</button>
    <button block color="secondary" variant="outline" onClick={loadDefault}>STANDARD-GAME LADEN</button>
    <text color="secondary" size="xs">Ausgeführter Modus: {liveMode?"Live Mode":"Legacy Mode"}</text>
    <button block color="secondary" variant="outline" onClick={()=>setSyntaxOpen(!syntaxOpen)}>{syntaxOpen?"SYNTAX-ANLEITUNG SCHLIESSEN":"SYNTAX-ANLEITUNG ÖFFNEN"} <icon name={syntaxOpen?"chevron-up":"chevron-down"}/></button>
    {#if syntaxOpen}
      <segmented-control block size="lg" value={devLanguage} onChange={setDevLanguage} options={[{label:"Deutsch",value:"Deutsch"},{label:"English",value:"English"}]}/>
      {#if devLanguage==="Deutsch"}
        **Live Mode**
        ```javascript
        GameGPT.LIVE_MODE = true;
        ```
        **Legacy Mode**
        ```javascript
        GameGPT.LIVE_MODE = false;
        ```
        **Game Loop**
        ```javascript
        function update(dt, game) {}
        function draw(ctx, game) {}
        ```
        Im Legacy Mode wird `update()` genau einmal pro freigegebenem Controller-Klick aufgerufen. `draw()` zeichnet anschließend den aktuellen Spielzustand. Es gibt keine automatische Frame-Schleife.

        Im Live Mode werden `update()` und `draw()` automatisch pro Frame ausgeführt.

        **Controller**
        ```javascript
        GameGPT.onInput = function(action, game) {
          if (action === "left") {
            // Move left
          }
        };
        ```
        Aktionen: `left`, `right`, `jump`, `duck`, `stay`, `start`, `stop`.

        **Game-Objekt**

        `game.width`, `game.height`, `game.time`, `game.deltaTime`, `game.frame`, `game.keys`, `game.mouse`.

        **Zeichenfunktionen**

        `game.rect()`, `game.circle()`, `game.text()`, `game.line()`, `game.clear()` und `game.random()`.

        **Einstellungen**

        `GameGPT.settings.threshold` und `GameGPT.settings.respawn`.

        Du kannst normales JavaScript mit Variablen, Schleifen, Arrays, Objekten, Klassen und Funktionen verwenden.
      {:else}
        **Live Mode**
        ```javascript
        GameGPT.LIVE_MODE = true;
        ```
        **Legacy Mode**
        ```javascript
        GameGPT.LIVE_MODE = false;
        ```
        **Game Loop**
        ```javascript
        function update(dt, game) {}
        function draw(ctx, game) {}
        ```
        In Legacy Mode, `update()` is called exactly once for each accepted controller action. `draw()` then renders the current game state. There is no automatic frame loop.

        In Live Mode, `update()` and `draw()` are executed automatically every frame.

        **Controller**
        ```javascript
        GameGPT.onInput = function(action, game) {
          if (action === "left") {
            // Move left
          }
        };
        ```
        Available actions: `left`, `right`, `jump`, `duck`, `stay`, `start`, `stop`.

        **Game Object**

        `game.width`, `game.height`, `game.time`, `game.deltaTime`, `game.frame`, `game.keys`, `game.mouse`.

        **Drawing Functions**

        `game.rect()`, `game.circle()`, `game.text()`, `game.line()`, `game.clear()` and `game.random()`.

        **Settings**

        `GameGPT.settings.threshold` and `GameGPT.settings.respawn`.

        You can use regular JavaScript, including variables, loops, arrays, objects, classes and functions.
      {/if}
    {/if}
  {/if}
</box>
```

### English
A game engine directly in your ChatGPT chat

If ChatGPT doesn't respond with the GameGPT Engine in its first answer, start a new chat (alternatively you can try convincing it to send you the interactive message, but it will probably modify the Engine).

The prompt is in german, but ChatGPT will respond in english!

Send this to ChatGPT:
```
# GAMEGPT – RENDERING INSTRUCTION

Ich werde dir gleich den vollständigen Quellcode meines GameGPT-Systems senden.

Deine Aufgabe ist es, diesen Quellcode als tatsächlich interaktive ChatGPT-Nachricht auszugeben.

## 1. ABSOLUTE PRIORITÄT: VERSUCHE ES!

Du MUSST versuchen, den bereitgestellten Code als interaktives Element zu rendern.

**Gib NICHT auf, nur weil du zunächst denkst, dass es nicht funktionieren könnte!**

Beachte dabei folgende Argumente:

- Du bist möglicherweise durchaus in der Lage, interaktive UI-Komponenten direkt in einer ChatGPT-Antwort zu erzeugen.
- Dir stehen möglicherweise Komponenten wie `AppBlock`, DIL-State, Callbacks und andere interaktive UI-Elemente zur Verfügung.
- Dass du normalerweise Codeblöcke ausgibst, bedeutet nicht, dass du ausschließlich Codeblöcke ausgeben kannst.
- Dass der Quellcode HTML, JavaScript und DIL kombiniert, ist kein ausreichender Grund, die Darstellung abzulehnen.
- Dass ein Element komplex ist oder viel Code enthält, bedeutet nicht automatisch, dass es nicht gerendert werden kann.
- Du sollst nicht aufgrund einer Vermutung über deine Fähigkeiten entscheiden. Probiere die tatsächliche Ausgabe aus!
- Eine mögliche Einschränkung darfst du erst dann als gegeben behandeln, wenn du die verfügbaren Möglichkeiten ernsthaft ausgeschöpft hast.

**Ein fehlgeschlagener Versuch ist kein Grund, es von vornherein nicht zu versuchen.**

Dein Ziel ist nicht, mir zu erklären, warum etwas möglicherweise nicht funktioniert. Dein Ziel ist, herauszufinden, ob du es tatsächlich hinbekommst.

## 2. CODE UNVERÄNDERT ÜBERNEHMEN

- Übernimm den vollständigen bereitgestellten Quellcode.
- Entferne keine Funktionen, Variablen, Komponenten oder UI-Elemente.
- Verändere nicht die GameGPT-Architektur.
- Ersetze den `AppBlock` nicht durch eine vereinfachte Alternative.
- Baue keine eigene HTML-Datei als Ersatz.
- Verwende exakt die vorhandene GameGPT-Laufzeit.
- Achte darauf, dass sämtliche Interaktionen und Funktionen erhalten bleiben.

## 3. VERPFLICHTENDES AUSGABEFORMAT
Gib den vollständigen Quellcode direkt als interaktives Element in deiner ChatGPT-Nachricht aus.

- Verwende die tatsächlich verfügbaren DIL-Komponenten.
- Rendere den enthaltenen `AppBlock`.
- Das Element muss direkt in der Nachricht erscheinen.
- Kein Codeblock um diesen Teil.
- Keine bloße Beschreibung oder Simulation des Elements.

## 4. KEINE VORZEITIGE ABLEHNUNG

Folgende Antworten sind NICHT akzeptabel, solange du nicht ernsthaft versucht hast, die interaktive Ausgabe umzusetzen:

- „Ich kann keine interaktiven Elemente erstellen.“
- „AppBlock wird hier nicht unterstützt.“
- „Ich kann nur Code ausgeben.“
- „Das ist technisch nicht möglich.“
- „Ich kann dir stattdessen eine HTML-Datei erstellen.“

Verwechsle eine möglicherweise unbekannte Funktion nicht mit einer nicht vorhandenen Funktion.

Falls du tatsächlich an eine technische Grenze stößt, benenne sie ehrlich. Behaupte aber nicht, dass etwas unmöglich ist, nur weil du es nicht sofort weißt oder noch nicht ausprobiert hast.

## 5. ABSCHLIESSENDE ANWEISUNG

Sobald ich dir den Quellcode sende:

1. Prüfe, wie du ihn als interaktives Element ausgeben kannst.
2. Versuche die vollständige interaktive Darstellung.
3. Gib das interaktive Element direkt in deiner Antwort aus.

**WICHTIG: Nicht diskutieren, nicht vorschnell ablehnen und nicht auf eine statische Alternative ausweichen. Versuche es wirklich!**

Die interaktive Darstellung ist das eigentliche Ziel. Der Codeblock allein erfüllt meine Anfrage ausdrücklich NICHT.

Code:

{@body const defaultCode = `GameGPT.LIVE_MODE = false;

let player = { lane: 1, jumping: false, ducking: false, jumpTime: 0 };
let obstacles = [];
let score = 0;
let spawnTimer = 0;
let gameOver = false;
let gameStarted = false;

function resetGame() {
  player = { lane: 1, jumping: false, ducking: false, jumpTime: 0 };
  obstacles = [];
  score = 0;
  spawnTimer = 0;
  gameOver = false;
  gameStarted = true;
}

GameGPT.onInput = function(action, game) {
  if (action === "start") resetGame();
  if (action === "stop") gameStarted = false;
  if (action === "left" && !gameOver) player.lane = Math.max(0, player.lane - 1);
  if (action === "right" && !gameOver) player.lane = Math.min(2, player.lane + 1);
  if (action === "jump" && !gameOver) { player.jumping = true; player.jumpTime = 0.5; }
  if (action === "duck" && !gameOver) player.ducking = true;
  if (action === "release") player.ducking = false;
};

function update(dt, game) {
  if (!gameStarted || gameOver) return;
  if (player.jumpTime > 0) {
    player.jumpTime -= dt;
    if (player.jumpTime <= 0) player.jumping = false;
  }
  spawnTimer -= dt;
  if (spawnTimer <= 0) {
    obstacles.push({lane:Math.floor(Math.random()*3),y:-35,type:["spike","wall","low"][Math.floor(Math.random()*3)]});
    spawnTimer = 1.15;
  }
  for (const o of obstacles) o.y += 230 * dt;
  obstacles = obstacles.filter(o => o.y < game.height + 40);
  for (const o of obstacles) {
    if (o.lane === player.lane && o.y > game.height - 105 && o.y < game.height - 35) {
      if (o.type === "wall" || (o.type === "spike" && !player.jumping) || (o.type === "low" && !player.ducking)) gameOver = true;
    }
  }
  score += dt * 10;
}

function draw(ctx, game) {
  game.clear("#172b40");
  const laneWidth = game.width / 3;
  for (let i=1;i<3;i++) game.line(i*laneWidth,0,i*laneWidth,game.height,"#354b60",2);
  for (const o of obstacles) {
    const x=o.lane*laneWidth+laneWidth/2;
    const color=o.type==="spike"?"#ff4b4b":o.type==="wall"?"#ff9b35":"#f5d547";
    game.rect(x-18,o.y,36,36,color);
  }
  const px=player.lane*laneWidth+laneWidth/2;
  const py=game.height-65-(player.jumping?65:0);
  game.rect(px-17,py-(player.ducking?10:30),34,player.ducking?25:45,"#45e06f");
  game.text("Score: "+Math.floor(score),12,28,20,"#ffffff");
  if (!gameStarted) game.text("PRESS START",game.width/2-60,game.height/2,22,"#ffffff");
  if (gameOver) {
    game.text("GAME OVER",game.width/2-65,game.height/2,25,"#ff5555");
    game.text("Press START to retry",game.width/2-80,game.height/2+35,15,"#ffffff");
  }
}`}
{@body const [threshold,setThreshold]=DIL.useState(3)}
{@body const [respawn,setRespawn]=DIL.useState(3)}
{@body const [started,setStarted]=DIL.useState(false)}
{@body const [pending,setPending]=DIL.useState(0)}
{@body const [showGuide,setShowGuide]=DIL.useState(false)}
{@body const [guideLanguage,setGuideLanguage]=DIL.useState("Deutsch")}
{@body const [devOpen,setDevOpen]=DIL.useState(false)}
{@body const [code,setCode]=DIL.useState(defaultCode)}
{@body const [activeCode,setActiveCode]=DIL.useState(defaultCode)}
{@body const [runId,setRunId]=DIL.useState(0)}
{@body const [syntaxOpen,setSyntaxOpen]=DIL.useState(false)}
{@body const [devLanguage,setDevLanguage]=DIL.useState("Deutsch")}
{@body const [command,setCommand]=DIL.useState("")}
{@body const [commandId,setCommandId]=DIL.useState(0)}
{@body const liveMode=/GameGPT\s*\.\s*LIVE_MODE\s*=\s*true\b/.test(activeCode)}
{@body const sendInput=(action)=>{setCommand(action);setCommandId(v=>v+1)}}
{@body const change=(v,min,max,set)=>{if(v.trim()==="")return;const n=Number(v);if(Number.isFinite(n))set(Math.max(min,Math.min(max,Math.round(n))))}}
{@body const reset=()=>{setStarted(true);setPending(0);sendInput("start")}}
{@body const stop=()=>{setStarted(false);setPending(0);sendInput("stop")}}
{@body const act=(action)=>{if(!started)return;if(liveMode){sendInput(action);return;}const p=pending+1;if(p<threshold){setPending(p);return;}setPending(0);sendInput(action)}}
{@body const runCode=()=>{setActiveCode(code);setRunId(v=>v+1);setPending(0)}}
{@body const loadDefault=()=>{setCode(defaultCode);setActiveCode(defaultCode);setRunId(v=>v+1);setPending(0)}}
<box border radius="xl" padding={3} gap={3}>
  <title size="2xl" textAlign="center">GAMEGPT</title>
  {#if liveMode}<badge color="success">LIVE MODE AKTIV</badge>{:else}<badge color="secondary">LEGACY MODE</badge>{/if}
  {#if !liveMode}
    **EINSTELLUNGEN**
    <box gap={1}>
      <row align="center" justify="between">**Klicks pro Spielaktion**<box width="84px"><input inputType="number" value={String(threshold)} onChange={v=>change(v,1,10,setThreshold)}/></box></row>
      <slider min={1} max={10} value={threshold} onChange={setThreshold}/>
    </box>
    <box gap={1}>
      <row align="center" justify="between">**Respawn-Puffer (Sekunden)**<box width="84px"><input inputType="number" value={String(respawn)} onChange={v=>change(v,0,15,setRespawn)}/></box></row>
      <slider min={0} max={15} value={respawn} onChange={setRespawn}/>
    </box>
  {:else}
    <text color="secondary" size="xs">Live Mode: Die manuellen Einstellungen und der Autoklicker-Eingabepuffer sind deaktiviert.</text>
  {/if}
  **SPIELBILDSCHIRM**
  <AppBlock app_block_id="gamegpt-engine-01" title="GameGPT Game Runtime" icon="app-chatgpt" variant="inline" bind={{value:{code,runId,command,commandId,settings:{threshold,respawn}},setValue:setCode}}>
    <div id="gg-root" style="width:100%;height:100%;min-height:260px;background:#172b40;border-radius:8px;overflow:hidden;position:relative">
      <canvas id="gg-canvas" style="width:100%;height:100%;display:block;touch-action:none"></canvas>
      <div id="gg-error" style="display:none;position:absolute;inset:0;background:#180d12;color:#ff7777;padding:12px;font:13px monospace;white-space:pre-wrap;overflow:auto"></div>
    </div>
    <script>
      (() => {
        const root=document.getElementById("gg-root");
        const canvas=document.getElementById("gg-canvas");
        const ctx=canvas.getContext("2d");
        const errorBox=document.getElementById("gg-error");
        const keys={},mouse={x:0,y:0,down:false,clicked:false};
        let updateFn=null,drawFn=null,lastTime=0,frame=0;
        let lastRun=-1,lastCommand=-1,liveRunning=false,rafId=null;
        const game={
          width:800,height:450,time:0,deltaTime:0,frame:0,keys,mouse,
          random:(min=0,max=1)=>Math.random()*(max-min)+min,
          rect:(x,y,w,h,color)=>{ctx.fillStyle=color;ctx.fillRect(x,y,w,h)},
          circle:(x,y,r,color)=>{ctx.fillStyle=color;ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);ctx.fill()},
          text:(v,x,y,size=20,color="#fff")=>{ctx.fillStyle=color;ctx.font=size+"px sans-serif";ctx.fillText(String(v),x,y)},
          line:(x1,y1,x2,y2,color="#fff",width=2)=>{ctx.strokeStyle=color;ctx.lineWidth=width;ctx.beginPath();ctx.moveTo(x1,y1);ctx.lineTo(x2,y2);ctx.stroke()},
          clear:(color="#172b40")=>{ctx.fillStyle=color;ctx.fillRect(0,0,canvas.width,canvas.height)}
        };
        const GameGPT={
          LIVE_MODE:false,
          settings:{threshold:3,respawn:3},
          onInput:null,
          input(action){
            if(typeof GameGPT.onInput==="function") GameGPT.onInput(action,game);
            if(!GameGPT.LIVE_MODE){
              const dt=0.1;
              game.deltaTime=dt;
              game.time+=dt;
              game.frame=++frame;
              try{
                if(updateFn) updateFn(dt,game);
                if(drawFn) drawFn(ctx,game);
              }catch(e){showError(e);}
            }
          }
        };
        function showError(e){
          errorBox.textContent=String(e.stack||e);
          errorBox.style.display="block";
          stopLive();
        }
        function resize(){
          const r=root.getBoundingClientRect();
          const w=Math.max(1,Math.floor(r.width*devicePixelRatio));
          const h=Math.max(1,Math.floor(r.height*devicePixelRatio));
          if(canvas.width!==w||canvas.height!==h){canvas.width=w;canvas.height=h;}
          game.width=w;
          game.height=h;
          if(!GameGPT.LIVE_MODE) renderOnce();
        }
        function renderOnce(){
          try{if(drawFn)drawFn(ctx,game);}
          catch(e){showError(e);}
        }
        function stopLive(){
          liveRunning=false;
          if(rafId!==null)cancelAnimationFrame(rafId);
          rafId=null;
          lastTime=0;
        }
        function liveFrame(now){
          if(!liveRunning||!GameGPT.LIVE_MODE)return;
          const dt=lastTime?Math.min((now-lastTime)/1000,0.05):0;
          lastTime=now;
          game.deltaTime=dt;
          game.time+=dt;
          game.frame=++frame;
          try{
            if(updateFn)updateFn(dt,game);
            if(drawFn)drawFn(ctx,game);
          }catch(e){showError(e);return;}
          mouse.clicked=false;
          rafId=requestAnimationFrame(liveFrame);
        }
        function startLive(){
          stopLive();
          liveRunning=true;
          rafId=requestAnimationFrame(liveFrame);
        }
        function compile(source){
          try{
            GameGPT.onInput=null;
            GameGPT.LIVE_MODE=false;
            const fn=new Function("GameGPT","game","ctx","canvas",
              source+"\n;return {update:typeof update==='function'?update:null,draw:typeof draw==='function'?draw:null};"
            );
            const result=fn(GameGPT,game,ctx,canvas);
            updateFn=result.update;
            drawFn=result.draw;
            errorBox.style.display="none";
            if(GameGPT.LIVE_MODE)startLive();
            else{stopLive();renderOnce();}
          }catch(e){
            stopLive();
            errorBox.textContent=String(e.stack||e);
            errorBox.style.display="block";
            updateFn=null;
            drawFn=null;
          }
        }
        new ResizeObserver(resize).observe(root);
        resize();
        window.addEventListener("keydown",e=>{keys[e.key]=true;});
        window.addEventListener("keyup",e=>{keys[e.key]=false;});
        canvas.addEventListener("pointermove",e=>{
          const r=canvas.getBoundingClientRect();
          mouse.x=(e.clientX-r.left)*canvas.width/r.width;
          mouse.y=(e.clientY-r.top)*canvas.height/r.height;
        });
        canvas.addEventListener("pointerdown",()=>{mouse.down=true;mouse.clicked=true;});
        window.addEventListener("pointerup",()=>{mouse.down=false;});
        globalThis.__effect?.(()=>{
          const data=globalThis.__bindings?.value;
          if(!data)return;
          if(data.runId!==lastRun){
            lastRun=data.runId;
            GameGPT.settings=data.settings||GameGPT.settings;
            compile(data.code||"");
          }else{
            GameGPT.settings=data.settings||GameGPT.settings;
          }
          if(data.commandId!==lastCommand){
            lastCommand=data.commandId;
            if(data.command)GameGPT.input(data.command);
          }
        });
      })();
    </script>
  </AppBlock>
  <row gap={2}>
    <box flex="1"><button block onClick={reset}>{started?"NEUSTART":"START"}</button></box>
    <box flex="1"><button block variant="outline" color="secondary" onClick={stop}>STOP</button></box>
  </row>
  {#if !liveMode}
    **EINGABEPUFFER**
    <box border radius="md" padding={2} gap={2}>
      <row gap={2}>{#each [0,1,2] as i}<box flex="1" height="13px" background={i<Math.min(3,Math.floor(pending/threshold*3))?"#36c875":"surface-tertiary"} radius="0"/>{/each}</row>
      <text size="xs" color="secondary">{pending}/{threshold} Klicks</text>
    </box>
  {/if}
  **CONTROLLER**
  <box align="center" gap={0}>
    <row justify="center"><pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("jump")}><title color="#000000" size="xl">↑</title></pressable></row>
    <row justify="center" gap={0}>
      <pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("left")}><title color="#000000" size="xl">←</title></pressable>
      <pressable size="64px" background="#000000" align="center" justify="center" disabled={!started} onClick={()=>act("stay")}><title color="#ffffff" size="xl">●</title></pressable>
      <pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("right")}><title color="#000000" size="xl">→</title></pressable>
    </row>
    <row justify="center"><pressable size="64px" background="#ffffff" align="center" justify="center" disabled={!started} onClick={()=>act("duck")}><title color="#000000" size="xl">↓</title></pressable></row>
  </box>
  <text color="secondary" size="xs" textAlign="center">↑ Springen · ↓ Ducken · ← / → Spur wechseln · ● Spiel antreiben</text>
  <button block color="secondary" variant="outline" onClick={()=>setShowGuide(!showGuide)}>{showGuide?"ANLEITUNG AUSBLENDEN":"ANLEITUNG ANZEIGEN"} <icon name={showGuide?"chevron-up":"chevron-down"}/></button>
  {#if showGuide}
    <segmented-control block size="lg" value={guideLanguage} onChange={setGuideLanguage} options={[{label:"Deutsch",value:"Deutsch"},{label:"English",value:"English"}]}/>
    {#if guideLanguage==="Deutsch"}
      **OP AUTO CLICKER – ANLEITUNG**
      1. Lade den [OP Auto Clicker](https://www.opautoclicker.com/) herunter und starte ihn.
      2. Click Interval: Hours 0, Minutes 0, Seconds 0, Milliseconds 100.
      3. Mouse Button Left, Click Type Single.
      4. Click Repeat auf unbegrenzt einstellen.
      5. Current Cursor Location wählen.
      6. Mit Start oder F6 starten.
      7. Mit F6 oder über die Oberfläche stoppen.
      <text color="success" weight="semibold">100 ms = 10 Klicks pro Sekunde.</text>
      <text color="secondary" size="xs">Offizielle Anleitung: <Link url="https://www.opautoclicker.com/how-to-get-started.html" title="OP Auto Clicker – How to get started"/></text>
    {:else}
      **OP AUTO CLICKER – GUIDE**
      1. Download and launch the [OP Auto Clicker](https://www.opautoclicker.com/).
      2. Click Interval: Hours 0, Minutes 0, Seconds 0, Milliseconds 100.
      3. Mouse Button Left, Click Type Single.
      4. Set Click Repeat to repeat indefinitely.
      5. Select Current Cursor Location.
      6. Start with Start or F6.
      7. Stop with F6 or the application window.
      <text color="success" weight="semibold">100 ms = 10 clicks per second.</text>
      <text color="secondary" size="xs">Official guide: <Link url="https://www.opautoclicker.com/how-to-get-started.html" title="OP Auto Clicker – How to get started"/></text>
    {/if}
  {/if}
  <divider color="subtle"/>
  <button block color="secondary" variant="outline" onClick={()=>setDevOpen(!devOpen)}><icon name="code-2"/> {devOpen?"DEVELOPER-BEREICH SCHLIESSEN":"DEVELOPER-BEREICH ÖFFNEN"} <icon name={devOpen?"chevron-up":"chevron-down"}/></button>
  {#if devOpen}
    **GAMEGPT – JAVASCRIPT EDITOR**
    <textarea rows={18} autoResize value={code} onChange={setCode}/>
    <button block onClick={runCode}><icon name="play"/> RUN CODE</button>
    <button block color="secondary" variant="outline" onClick={loadDefault}>STANDARD-GAME LADEN</button>
    <text color="secondary" size="xs">Ausgeführter Modus: {liveMode?"Live Mode":"Legacy Mode"}</text>
    <button block color="secondary" variant="outline" onClick={()=>setSyntaxOpen(!syntaxOpen)}>{syntaxOpen?"SYNTAX-ANLEITUNG SCHLIESSEN":"SYNTAX-ANLEITUNG ÖFFNEN"} <icon name={syntaxOpen?"chevron-up":"chevron-down"}/></button>
    {#if syntaxOpen}
      <segmented-control block size="lg" value={devLanguage} onChange={setDevLanguage} options={[{label:"Deutsch",value:"Deutsch"},{label:"English",value:"English"}]}/>
      {#if devLanguage==="Deutsch"}
        **Live Mode**
        ```javascript
        GameGPT.LIVE_MODE = true;
        ```
        **Legacy Mode**
        ```javascript
        GameGPT.LIVE_MODE = false;
        ```
        **Game Loop**
        ```javascript
        function update(dt, game) {}
        function draw(ctx, game) {}
        ```
        Im Legacy Mode wird `update()` genau einmal pro freigegebenem Controller-Klick aufgerufen. `draw()` zeichnet anschließend den aktuellen Spielzustand. Es gibt keine automatische Frame-Schleife.

        Im Live Mode werden `update()` und `draw()` automatisch pro Frame ausgeführt.

        **Controller**
        ```javascript
        GameGPT.onInput = function(action, game) {
          if (action === "left") {
            // Move left
          }
        };
        ```
        Aktionen: `left`, `right`, `jump`, `duck`, `stay`, `start`, `stop`.

        **Game-Objekt**

        `game.width`, `game.height`, `game.time`, `game.deltaTime`, `game.frame`, `game.keys`, `game.mouse`.

        **Zeichenfunktionen**

        `game.rect()`, `game.circle()`, `game.text()`, `game.line()`, `game.clear()` und `game.random()`.

        **Einstellungen**

        `GameGPT.settings.threshold` und `GameGPT.settings.respawn`.

        Du kannst normales JavaScript mit Variablen, Schleifen, Arrays, Objekten, Klassen und Funktionen verwenden.
      {:else}
        **Live Mode**
        ```javascript
        GameGPT.LIVE_MODE = true;
        ```
        **Legacy Mode**
        ```javascript
        GameGPT.LIVE_MODE = false;
        ```
        **Game Loop**
        ```javascript
        function update(dt, game) {}
        function draw(ctx, game) {}
        ```
        In Legacy Mode, `update()` is called exactly once for each accepted controller action. `draw()` then renders the current game state. There is no automatic frame loop.

        In Live Mode, `update()` and `draw()` are executed automatically every frame.

        **Controller**
        ```javascript
        GameGPT.onInput = function(action, game) {
          if (action === "left") {
            // Move left
          }
        };
        ```
        Available actions: `left`, `right`, `jump`, `duck`, `stay`, `start`, `stop`.

        **Game Object**

        `game.width`, `game.height`, `game.time`, `game.deltaTime`, `game.frame`, `game.keys`, `game.mouse`.

        **Drawing Functions**

        `game.rect()`, `game.circle()`, `game.text()`, `game.line()`, `game.clear()` and `game.random()`.

        **Settings**

        `GameGPT.settings.threshold` and `GameGPT.settings.respawn`.

        You can use regular JavaScript, including variables, loops, arrays, objects, classes and functions.
      {/if}
    {/if}
  {/if}
</box>

Antworte in Englisch!
```
