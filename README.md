<!DOCTYPE html>
<html lang="it">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>I Tempi Passati in Inglese</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=Source+Sans+3:ital,wght@0,300;0,400;0,600;1,300&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #faf7f2;
    --ink: #1a1612;
    --muted: #6b5e4e;
    --rule: #d4c9b8;
    --c1: #a05a1e;   /* past simple – warm amber brown */
    --c2: #1d6e7a;   /* past continuous – teal */
    --c3: #7a3b5e;   /* past perfect – mulberry */
    --c4: #4a5d23;   /* past perfect continuous – olive */
    --c1-light: #f7ece0;
    --c2-light: #e3f1f3;
    --c3-light: #f4e8ef;
    --c4-light: #eef2e2;
  }

  * { box-sizing: border-box; margin: 0; padding: 0; }

  body {
    font-family: 'Source Sans 3', 'Segoe UI', system-ui, sans-serif;
    background: var(--bg);
    color: var(--ink);
    font-size: 16px;
    line-height: 1.7;
  }

  /* ── HEADER ── */
  header {
    background: var(--ink);
    color: var(--bg);
    padding: 3.5rem 2rem 3rem;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  header::before {
    content: '';
    position: absolute; inset: 0;
    background: repeating-linear-gradient(
      45deg, transparent, transparent 18px,
      rgba(255,255,255,0.03) 18px, rgba(255,255,255,0.03) 19px
    );
  }
  header .flag { font-size: 2rem; margin-bottom: 0.75rem; display: block; }
  header h1 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: clamp(1.9rem, 5vw, 3rem);
    font-weight: 900;
    letter-spacing: -0.02em;
    line-height: 1.15;
  }
  header p {
    margin-top: 0.8rem;
    font-size: 1rem;
    font-weight: 300;
    color: rgba(250,247,242,0.7);
    font-style: italic;
  }

  /* ── INTRO BOX ── */
  .intro {
    max-width: 720px;
    margin: 2.5rem auto;
    padding: 1.5rem 1.5rem;
    font-size: 1.02rem;
    color: var(--muted);
    font-style: italic;
    text-align: center;
    border-top: 1px solid var(--rule);
    border-bottom: 1px solid var(--rule);
  }

  /* ── TENSE CARDS ── */
  .cards {
    max-width: 760px;
    margin: 0 auto 3rem;
    padding: 0 1.2rem;
    display: flex;
    flex-direction: column;
    gap: 2.5rem;
  }

  .card {
    border-radius: 4px;
    overflow: hidden;
    box-shadow: 0 2px 12px rgba(0,0,0,0.07);
    border: 1px solid var(--rule);
  }

  .card-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 1.2rem 1.5rem;
    color: white;
  }
  .card[data-t="1"] .card-header { background: var(--c1); }
  .card[data-t="2"] .card-header { background: var(--c2); }
  .card[data-t="3"] .card-header { background: var(--c3); }
  .card[data-t="4"] .card-header { background: var(--c4); }

  .card-num {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 2.4rem;
    font-weight: 900;
    opacity: 0.4;
    line-height: 1;
    min-width: 2.2rem;
  }
  .card-title h2 {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 1.35rem;
    font-weight: 700;
    line-height: 1.2;
  }
  .card-title .it-name {
    font-size: 0.82rem;
    font-weight: 300;
    opacity: 0.85;
    font-style: italic;
  }

  .card-body {
    padding: 1.4rem 1.5rem;
    background: white;
    display: grid;
    gap: 1.2rem;
  }

  /* formula */
  .formula {
    display: inline-block;
    font-family: 'Source Sans 3', monospace;
    font-size: 0.9rem;
    font-weight: 600;
    padding: 0.35rem 0.9rem;
    border-radius: 3px;
    letter-spacing: 0.02em;
  }
  .card[data-t="1"] .formula { background: var(--c1-light); color: var(--c1); }
  .card[data-t="2"] .formula { background: var(--c2-light); color: var(--c2); }
  .card[data-t="3"] .formula { background: var(--c3-light); color: var(--c3); }
  .card[data-t="4"] .formula { background: var(--c4-light); color: var(--c4); }

  /* uses */
  .uses-title {
    font-weight: 600;
    font-size: 0.78rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    margin-bottom: 0.4rem;
  }
  .use-item {
    display: flex;
    gap: 0.7rem;
    margin-bottom: 0.4rem;
    font-size: 0.97rem;
  }
  .use-item .dot {
    width: 8px; height: 8px;
    border-radius: 50%;
    margin-top: 0.5rem;
    flex-shrink: 0;
  }
  .card[data-t="1"] .dot { background: var(--c1); }
  .card[data-t="2"] .dot { background: var(--c2); }
  .card[data-t="3"] .dot { background: var(--c3); }
  .card[data-t="4"] .dot { background: var(--c4); }

  .use-it { color: var(--muted); font-style: italic; font-size: 0.88rem; }

  /* examples */
  .examples-title {
    font-weight: 600;
    font-size: 0.78rem;
    text-transform: uppercase;
    letter-spacing: 0.08em;
    color: var(--muted);
    margin-bottom: 0.5rem;
  }
  .example-row {
    border-left: 3px solid var(--rule);
    padding: 0.4rem 0.8rem;
    margin-bottom: 0.5rem;
    font-size: 0.97rem;
  }
  .card[data-t="1"] .example-row { border-color: var(--c1); }
  .card[data-t="2"] .example-row { border-color: var(--c2); }
  .card[data-t="3"] .example-row { border-color: var(--c3); }
  .card[data-t="4"] .example-row { border-color: var(--c4); }

  .example-row .en { font-weight: 600; }
  .example-row .en em {
    font-style: normal;
    text-decoration: underline;
    text-decoration-thickness: 2px;
  }
  .card[data-t="1"] .example-row .en em { text-decoration-color: var(--c1); }
  .card[data-t="2"] .example-row .en em { text-decoration-color: var(--c2); }
  .card[data-t="3"] .example-row .en em { text-decoration-color: var(--c3); }
  .card[data-t="4"] .example-row .en em { text-decoration-color: var(--c4); }

  .example-row .it { font-size: 0.88rem; color: var(--muted); font-style: italic; margin-top: 0.1rem; }

  /* tip */
  .tip {
    font-size: 0.88rem;
    padding: 0.8rem 1rem;
    border-radius: 3px;
    line-height: 1.5;
  }
  .card[data-t="1"] .tip { background: var(--c1-light); color: var(--c1); }
  .card[data-t="2"] .tip { background: var(--c2-light); color: var(--c2); }
  .card[data-t="3"] .tip { background: var(--c3-light); color: var(--c3); }
  .card[data-t="4"] .tip { background: var(--c4-light); color: var(--c4); }
  .tip strong { font-weight: 700; }

  /* ── FOOTER ── */
  footer {
    text-align: center;
    padding: 2rem 1rem 3rem;
    font-size: 0.82rem;
    color: var(--muted);
    border-top: 1px solid var(--rule);
  }
  footer strong { color: var(--ink); }

  @media (max-width: 500px) {
    .card-body { padding: 1.1rem 1rem; }
    .card-header { padding: 1rem 1rem; }
  }
</style>
</head>
<body>

<header>
  <span class="flag">🇬🇧 🇮🇹</span>
  <h1>I Tempi Passati<br>in Inglese</h1>
  <p>Una guida per studenti di madrelingua italiana</p>
</header>

<p class="intro">
  In inglese esistono quattro tempi passati principali. Ognuno ha un uso preciso —
  e spesso <em>non</em> corrisponde esattamente a un tempo italiano.
  Questa guida ti aiuta a capirli uno per uno.
</p>

<div class="cards">

  <!-- 1. PAST SIMPLE -->
  <div class="card" data-t="1">
    <div class="card-header">
      <div class="card-num">1</div>
      <div class="card-title">
        <h2>Past Simple</h2>
        <div class="it-name">Corrisponde al Passato Prossimo, al Passato Remoto e spesso all'Imperfetto italiano</div>
      </div>
    </div>
    <div class="card-body">
      <div>
        <div class="uses-title">Forma</div>
        <span class="formula">soggetto + verbo al passato &nbsp;(-ed per i regolari; forme irregolari)</span><br>
        <span class="formula">negativo / domanda: did / didn't + verbo base</span>
      </div>
      <div>
        <div class="uses-title">Quando si usa</div>
        <div class="use-item"><span class="dot"></span><div>Azioni completate e concluse in un momento passato definito<br><span class="use-it">→ "ieri ho visto un film" → I <u>watched</u> a film yesterday</span></div></div>
        <div class="use-item"><span class="dot"></span><div>Sequenze di azioni una dopo l'altra<br><span class="use-it">→ "sono uscito, ho preso l'auto e sono arrivato in ufficio" → I <u>left</u>, <u>got</u> in the car and <u>arrived</u> at the office</span></div></div>
        <div class="use-item"><span class="dot"></span><div>Abitudini e situazioni passate ormai finite<br><span class="use-it">→ "da bambino giocavo a calcio" → As a child I <u>played</u> football</span></div></div>
      </div>
      <div>
        <div class="examples-title">Esempi</div>
        <div class="example-row">
          <div class="en">We <em>visited</em> Rome last summer.</div>
          <div class="it">Abbiamo visitato Roma l'estate scorsa.</div>
        </div>
        <div class="example-row">
          <div class="en">She <em>didn't go</em> to the party.</div>
          <div class="it">Non è andata alla festa.</div>
        </div>
        <div class="example-row">
          <div class="en">Shakespeare <em>wrote</em> 37 plays.</div>
          <div class="it">Shakespeare scrisse 37 opere teatrali.</div>
        </div>
      </div>
      <div class="tip">⚠️ <strong>Attenzione:</strong> dopo <em>did / didn't</em> il verbo torna alla forma base: si dice <em>I didn't <strong>go</strong></em>, non <em>I didn't went</em>. Il tempo passato è già espresso da <em>did</em>!</div>
    </div>
  </div>

  <!-- 2. PAST CONTINUOUS -->
  <div class="card" data-t="2">
    <div class="card-header">
      <div class="card-num">2</div>
      <div class="card-title">
        <h2>Past Continuous</h2>
        <div class="it-name">Simile a "stare + gerundio" al passato → non ha un equivalente esatto in italiano</div>
      </div>
    </div>
    <div class="card-body">
      <div>
        <div class="uses-title">Forma</div>
        <span class="formula">was / were + verbo -ing</span>
      </div>
      <div>
        <div class="uses-title">Quando si usa</div>
        <div class="use-item"><span class="dot"></span><div>Azione in corso in un momento preciso del passato<br><span class="use-it">→ "alle 8 stavo cenando" → At 8 o'clock I <u>was having</u> dinner</span></div></div>
        <div class="use-item"><span class="dot"></span><div>Azione interrotta da un'altra azione (breve, al Past Simple)<br><span class="use-it">→ "dormivo quando ha chiamato Marco" → I <u>was sleeping</u> when Marco <u>called</u></span></div></div>
        <div class="use-item"><span class="dot"></span><div>Azioni parallele in corso allo stesso tempo<br><span class="use-it">→ "io cucinavo e lui leggeva" → I <u>was cooking</u> while he <u>was reading</u></span></div></div>
      </div>
      <div>
        <div class="examples-title">Esempi</div>
        <div class="example-row">
          <div class="en">She <em>was studying</em> all evening.</div>
          <div class="it">Studiava / stava studiando tutta la sera.</div>
        </div>
        <div class="example-row">
          <div class="en">They <em>were walking</em> home when it started to rain.</div>
          <div class="it">Tornavano a casa quando ha iniziato a piovere.</div>
        </div>
        <div class="example-row">
          <div class="en">What <em>were you doing</em> at midnight?</div>
          <div class="it">Che facevi a mezzanotte?</div>
        </div>
      </div>
      <div class="tip">⚠️ <strong>Attenzione:</strong> si usa spesso con <em>while</em> (mentre) e <em>when</em> (quando). Con <em>while</em> si usa il Past Continuous, con <em>when</em> spesso il Past Simple: <em>While I was cooking, the phone rang.</em></div>
    </div>
  </div>

  <!-- 3. PAST PERFECT -->
  <div class="card" data-t="3">
    <div class="card-header">
      <div class="card-num">3</div>
      <div class="card-title">
        <h2>Past Perfect</h2>
        <div class="it-name">Corrisponde al Trapassato Prossimo italiano (avevo mangiato, ero andato)</div>
      </div>
    </div>
    <div class="card-body">
      <div>
        <div class="uses-title">Forma</div>
        <span class="formula">had + participio passato</span>
      </div>
      <div>
        <div class="uses-title">Quando si usa</div>
        <div class="use-item"><span class="dot"></span><div>Azione avvenuta <strong>prima</strong> di un'altra azione passata<br><span class="use-it">→ "il film era già cominciato quando siamo arrivati" → The film <u>had already started</u> when we <u>arrived</u></span></div></div>
        <div class="use-item"><span class="dot"></span><div>Per chiarire l'ordine di due eventi passati<br><span class="use-it">→ "non l'avevo mai visto prima di quel giorno" → I <u>had never seen</u> him before that day</span></div></div>
        <div class="use-item"><span class="dot"></span><div>Il discorso indiretto: il Passato Prossimo diventa Past Perfect<br><span class="use-it">→ "ha detto che aveva perso le chiavi" → He said he <u>had lost</u> his keys</span></div></div>
      </div>
      <div>
        <div class="examples-title">Esempi</div>
        <div class="example-row">
          <div class="en">When I got home, my parents <em>had already eaten</em>.</div>
          <div class="it">Quando sono arrivato a casa, i miei avevano già mangiato.</div>
        </div>
        <div class="example-row">
          <div class="en">She <em>had never seen</em> snow before moving to Italy.</div>
          <div class="it">Non aveva mai visto la neve prima di trasferirsi in Italia.</div>
        </div>
        <div class="example-row">
          <div class="en">The train <em>had left</em>, so we took a bus.</div>
          <div class="it">Il treno era già partito, così abbiamo preso un autobus.</div>
        </div>
      </div>
      <div class="tip">💡 <strong>Suggerimento:</strong> se l'ordine degli eventi è già chiaro (per esempio con <em>before</em> o <em>after</em>), il Past Perfect è facoltativo: <em>After he finished (had finished) work, he went home.</em></div>
    </div>
  </div>

  <!-- 4. PAST PERFECT CONTINUOUS -->
  <div class="card" data-t="4">
    <div class="card-header">
      <div class="card-num">4</div>
      <div class="card-title">
        <h2>Past Perfect Continuous</h2>
        <div class="it-name">Non esiste in italiano → si traduce con il Trapassato e la durata ("stavo studiando da…", "avevo studiato per…")</div>
      </div>
    </div>
    <div class="card-body">
      <div>
        <div class="uses-title">Forma</div>
        <span class="formula">had been + verbo -ing</span>
      </div>
      <div>
        <div class="uses-title">Quando si usa</div>
        <div class="use-item"><span class="dot"></span><div>Azione di lunga durata in corso prima di un momento del passato, con enfasi sulla <strong>durata</strong><br><span class="use-it">→ "stava guidando da cinque ore quando si è fermato" → He <u>had been driving</u> for five hours when he stopped</span></div></div>
        <div class="use-item"><span class="dot"></span><div>La <strong>causa</strong> di uno stato o situazione passata<br><span class="use-it">→ "era stanco perché aveva corso" → He was tired because he <u>had been running</u></span></div></div>
      </div>
      <div>
        <div class="examples-title">Esempi</div>
        <div class="example-row">
          <div class="en">She <em>had been waiting</em> for an hour when the bus finally arrived.</div>
          <div class="it">Aspettava / aveva aspettato da un'ora quando l'autobus è finalmente arrivato.</div>
        </div>
        <div class="example-row">
          <div class="en">The ground was wet because it <em>had been raining</em>.</div>
          <div class="it">Il terreno era bagnato perché aveva piovuto / era stato a piovere.</div>
        </div>
        <div class="example-row">
          <div class="en">They <em>had been living</em> in London for ten years before moving here.</div>
          <div class="it">Vivevano a Londra da dieci anni prima di trasferirsi qui.</div>
        </div>
      </div>
      <div class="tip">💡 <strong>Past Perfect vs. P.P. Continuous:</strong> <em>"She had written three letters"</em> = le aveva finite (risultato). <em>"She had been writing letters all morning"</em> = le stava scrivendo, enfasi sul processo e sulla durata. La differenza è tra <strong>risultato</strong> e <strong>processo</strong>.</div>
    </div>
  </div>

</div>

<footer>
  <strong>Buono studio! 📚</strong><br>
  Questa guida è stata preparata dal tuo insegnante per aiutarti a capire i tempi passati inglesi.
</footer>

</body>
</html>
