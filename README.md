# Grafici Srebrenica

Tre grafici interattivi autonomi, pronti per GitHub Pages e per l'embed via iframe.

| Cartella | Grafico | Altezza consigliata |
|---|---|---|
| `coorti/` | Le 8.373 vittime di Srebrenica per anno di nascita | `740` |
| `due-srebrenica/` | Le due Srebrenica: le età di chi scomparve a Potočari e di chi scomparve nel bosco | `660` |
| `cognomi/` | I cognomi delle 8.373 vittime di Srebrenica (nuvola di parole) | `960` |

Ogni file è autonomo: nessuna libreria esterna, nessuna chiamata di rete a runtime.
L'unica risorsa remota sono i font Google (Newsreader e Archivo), con fallback di sistema
già dichiarato se non caricano.

---

## 1. Pubblicare su GitHub Pages

Da questa cartella:

```bash
git init -b main
git add -A
git commit -m "Grafici Srebrenica per Fanpage"
gh repo create srebrenica-grafici --public --source=. --push
```

Poi attivare Pages:

```bash
gh api -X POST repos/:owner/srebrenica-grafici/pages -f source[branch]=main -f source[path]=/
```

In alternativa, a mano: **Settings → Pages → Source**, ramo `main`, cartella `/ (root)`, Salva.

Dopo un paio di minuti i grafici sono a:

- `https://<utente>.github.io/srebrenica-grafici/coorti/`
- `https://<utente>.github.io/srebrenica-grafici/due-srebrenica/`

La pagina `index.html` alla radice mostra entrambi in anteprima, utile per il controllo finale.

---

## 2. Embeddare in un articolo

Sostituire `<utente>` con il proprio nome utente GitHub.

```html
<iframe src="https://<utente>.github.io/srebrenica-grafici/coorti/"
        width="100%" height="740" scrolling="no" loading="lazy"
        style="border:0;display:block;max-width:100%"
        title="Le 8.373 vittime di Srebrenica per anno di nascita"></iframe>
```

```html
<iframe src="https://<utente>.github.io/srebrenica-grafici/due-srebrenica/"
        width="100%" height="660" scrolling="no" loading="lazy"
        style="border:0;display:block;max-width:100%"
        title="Le due Srebrenica: le età di chi scomparve a Potočari e nel bosco"></iframe>
```

```html
<iframe src="https://<utente>.github.io/srebrenica-grafici/cognomi/"
        width="100%" height="960" scrolling="no" loading="lazy"
        style="border:0;display:block;max-width:100%"
        title="I cognomi delle 8.373 vittime di Srebrenica"></iframe>
```

### Altezza automatica (facoltativo, consigliato)

Con l'altezza fissa resta un po' di spazio bianco sul desktop, perché i grafici sono più
compatti quando la colonna è larga. Ogni grafico comunica la propria altezza reale alla
pagina che lo ospita. Incollare **una volta sola** nella pagina dell'articolo:

```html
<script>
window.addEventListener('message', function (e) {
  var d = e.data;
  if (!d || d.type !== 'fp-embed-height') return;
  var frames = document.querySelectorAll('iframe');
  for (var i = 0; i < frames.length; i++) {
    if (frames[i].contentWindow === e.source) frames[i].style.height = d.height + 'px';
  }
});
</script>
```

Se il CMS non consente script inline, lasciare l'altezza fissa: funziona comunque.

---

## Fonti

**Grafico 1 — anno di nascita.** Nomi dall'elenco del Memoriale di Potočari
([Remembering Srebrenica](https://srebrenica.org.uk/what-happened/list-victims)); anni di
nascita da [RFE/RL, *Faces of Srebrenica*](https://www.rferl.org/a/27114531.html), 2015.
8.373 persone, di cui 8.150 con anno di nascita noto e 223 senza, raccolte nella colonna
separata a destra.

**Grafico 3 — i cognomi.** Stesse fonti del grafico 1. I cognomi distinti sono 526.
La nuvola ne mostra 177 (quelli con almeno 10 vittime, l'87,5% dei morti) su schermo largo,
103 su tablet e 60 su telefono: la soglia si adatta alla larghezza e il sottotitolo del
grafico dichiara sempre che cosa è effettivamente a schermo. La dimensione del testo cresce
con la radice quadrata del numero di vittime. **Attenzione:** la nuvola serve a mostrare la
concentrazione dei cognomi, non a confrontarli fra loro — l'occhio non legge le aree con
precisione. Per i confronti usare `04_cognomi.csv`.

**Grafico 2 — Potočari e il bosco.** Helge Brunborg, Ewa Tabeau, Arve Hetland,
[*Missing and Dead from Srebrenica: the 2005 Report and List*](https://www.icty.org/x/file/About/OTP/War_Demographics/en/popovic_srebrenica_050916.pdf),
ICTY — Ufficio del Procuratore, perizia per il processo Popović e altri (IT-05-88),
16 novembre 2005, tabelle 9b e 9c. La perizia classifica per **luogo di sparizione** — dove la
persona fu vista viva l'ultima volta — che il rapporto stesso (p. 4) precisa non essere
necessariamente il luogo dell'uccisione: per questo il titolo dice «scomparve» e non «morì».
**Attenzione: il grafico mostra solo due dei quattordici
luoghi di sparizione** — 3.155 persone, il 41% delle 7.661 della lista ICTY. Le altre 4.506
morirono a Kravica, Konjević Polje, Kamenica e altrove e non compaiono in nessuna delle due
colonne. Per questo i conteggi per fascia d'età di questo grafico sono più bassi di quelli
del grafico 1, che invece copre tutte le vittime: **le due serie non vanno confrontate**.

### Avvertenze

- I due grafici poggiano su **universi diversi** (8.373 e 7.661), con criteri di inclusione
  diversi. Non vanno sommati né sovrapposti. Le loro distribuzioni per età, calcolate in
  modo indipendente, coincidono entro sei decimi di punto in ogni classe.
- La cifra ufficiale citata di solito è 8.372, ma due fonti indipendenti elencano
  entrambe 8.373 nomi, e i due elenchi coincidono record per record.
- I cognomi distinti sono **526, non 529**: la pagina inglese del Memoriale mescola due
  caratteri diversi per la lettera Đ (U+0110 e U+00D0) e spezza sette cognomi in doppioni.
  Il conteggio va fatto sulla versione RFE/RL dei nomi.
- Si usa **l'anno di nascita e mai la data completa**: nella fonte 490 persone risultano
  nate il 1º gennaio contro le 22 attese per caso, segnaposto per «anno noto, giorno
  ignoto». L'età indicata può quindi oscillare di un anno.

---

Grafici creati con Claude Opus 5.
