Files for the on-device passport reader (`src/screens/PassportScan/recognize.ts`), served with the page so that
recognition needs no network and no CDN:

- `mrz.traineddata` — a Tesseract LSTM model trained on the OCR-B font of machine-readable zones (passports, ID
  cards). From https://github.com/DoubangoTelecom/tesseractMRZ (`tessdata_fast`), BSD 3-Clause.
- `worker.min.js` — the tesseract.js 7.0.0 worker (copy of `node_modules/tesseract.js/dist/worker.min.js`), Apache-2.0.
- `tesseract-core-simd-lstm.wasm.js` — the tesseract.js-core 7.0.0 engine, LSTM only, WebAssembly SIMD, the wasm inlined
  (copy of `node_modules/tesseract.js-core/tesseract-core-simd-lstm.wasm.js`), Apache-2.0.

When tesseract.js is upgraded, copy the two engine files again. If the local engine cannot start (no WebAssembly
SIMD), `recognize.ts` falls back to the engine on the jsDelivr CDN.
