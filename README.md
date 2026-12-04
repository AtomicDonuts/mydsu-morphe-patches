# MyDSU Offline QR Patch (for Morphe)

Modulo patch indipendente compatibile con **Morphe Manager** / **Morphe Desktop** per l'app Android **MyDSU** (`com.ristocloudgroup.mydsu`).

Abilita istantaneamente (**0 ms offline**) la schermata `OfflinePage` con il QR code crittografico dinamico tramite la scorciatoia **"QR Mensa"** (e, opzionalmente, un'icona dedicata nel launcher), lasciando invariato l'avvio normale dell'app e intatti i binari nativi Flutter.

---

## 📱 Come applicare la patch da smartphone (Morphe Manager)

<a href="https://morphe.software/add-source?github=AtomicDonuts/mydsu-morphe-patches">
  <img src=".github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

1. **Aggiungi la sorgente**: tocca il pulsante **Add to Morphe** sopra (oppure in **Morphe Manager → Sources → `+` → Remote** inserisci `github.com/AtomicDonuts/mydsu-morphe-patches`).
2. **Seleziona MyDSU**: in **Patcher → Select an app**, scegli **MyDSU** direttamente tra le app già installate sul dispositivo (oppure gestisci il download/selezione direttamente tramite Morphe).
3. **Applica e installa**: verifica che **"QR Mensa Offline Shortcut"** sia attiva (nelle opzioni puoi attivare *"Mostra anche icona nel Drawer"*), tocca **Patch** e poi **Install**. Completa il login iniziale una sola volta.

---

## 🩹 Patches list

<!-- PATCHES_START -->
> **[v1.0.0](https://github.com/AtomicDonuts/mydsu-morphe-patches/releases/tag/v1.0.0)**&nbsp;&nbsp;&middot;&nbsp;&nbsp;`main`&nbsp;&nbsp;&middot;&nbsp;&nbsp;**1 patch** across **1 app**&nbsp;&nbsp;&middot;&nbsp;&nbsp;[Full details](PATCHES.md)

| # | App | Patches | Version | Package |
|---|---|---|---|---|
| 1 | [**MyDSU**](PATCHES.md#mydsu-comristocloudgroupmydsu) | 1 | `2026.3.10` | [`com.ristocloudgroup.mydsu`](https://play.google.com/store/apps/details?id=com.ristocloudgroup.mydsu) |
<!-- PATCHES_END -->

---

## 🛠️ Compilazione locale

```bash
./gradlew :patches:buildAndroid
```

---

## ⚖️ Note Legali, Licenza ed Esonero di Responsabilità

- **Nessuna affiliazione:** progetto indipendente e non ufficiale, non affiliato né approvato da **RistoCloud S.r.l. / RistoCloud Group** (`com.ristocloudgroup.mydsu`), **DSU Toscana** o **Morphe**. Tutti i marchi citati appartengono ai rispettivi proprietari e sono usati a solo scopo descrittivo e di compatibilità.
- **Nessun binario proprietario:** questa repository contiene solo codice sorgente delle patch e non distribuisce APK o file proprietari dell'app originale.
- **Finalità e sicurezza:** realizzata a scopo educativo e di accessibilità/interoperabilità personale; non aggira l'autenticazione, non altera i meccanismi crittografici del QR code e richiede un account legittimamente autenticato.
- **Esclusione di garanzia ("AS IS"):** il software è fornito così com'è, senza alcuna garanzia; l'utente si assume ogni responsabilità derivante dall'uso dell'app modificata.
- **Licenza:** codice rilasciato sotto **GNU GPLv3** ([`LICENSE`](LICENSE)). I riferimenti a Morphe rispettano il file [`NOTICE`](NOTICE).
