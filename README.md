# BeatMap

Upload a WAV or MP3 to see classified kicks, snares, hats and toms on a playback timeline.

[Live demo](https://beat-map-seven.vercel.app/) · [Inference API source](https://huggingface.co/spaces/jayy02/BeatMap-api/tree/main)

## Run from a checkout

Use Node.js 24 LTS.

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and choose a WAV or MP3 under three minutes. Use a clip at least one second long so there is a full analysis window.
The frontend uses the public Hugging Face API without a key. The first upload can take longer while the Space wakes up.

Run `npm run lint` and `npm run build` to check the production frontend. The build downloads the Geist fonts from Google Fonts.

The CNN training scripts and weights are in `TRAINING FILES/`. Running the web app uses the deployed weights.
