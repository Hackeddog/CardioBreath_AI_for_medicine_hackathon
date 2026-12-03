# CardioBreath demo: voiceover script

Voice: en-US-AndrewMultilingualNeural (Edge neural TTS), rate +4%.

**hook**: Nearly eighty percent of obstructive sleep apnea goes undiagnosed. The gold-standard test, an overnight sleep study, costs thousands of dollars and comes with months-long waitlists.

**title**: CardioBreath screens for sleep apnea from something far cheaper: a single-lead overnight ECG.

**start**: This is the CardioBreath web app. A FastAPI backend runs a five-model ensemble on an ordinary CPU, and the status light says it's ready.

**sample**: Let's screen a night from the held-out test set, a recording the model never saw in training. CardioBreath filters the ECG, finds every heartbeat, and derives breathing and heart-rate signals for each minute of the night.

**result**: Seconds later, the result is in. An estimated apnea burden of thirty-seven point nine apnea minutes per hour. That's severe, and it lands right next to the sleep lab's own reference of thirty-seven point six. It comes with a ninety percent interval, and a plain next step: refer for a sleep study.

**quality**: Signal quality is checked minute by minute. Noisy minutes are set aside instead of guessed, and a rhythm check flags irregular heartbeats that could fool the model.

**cutoff**: Clinicians stay in control. Lowering the cutoff trades specificity for sensitivity, and the backend re-scores the whole night.

**noise**: We can stress-test it, too. Adding ten decibels of electrode noise barely moves the estimate.

**night**: The night view shows apnea probability for every minute. The model is on top, the sleep lab's scoring underneath, and they line up across all eight and a half hours.

**signals**: Pick any minute and open the signal inspector. Here's the ECG, the breathing signal derived from it, and the beat-to-beat heart rate. The heat strip shows where the model was looking when it made its call.

**upload**: You can also bring your own recording. Upload a CSV with a single ECG column, and it goes through the same pipeline, end to end.

**how**: Under the hood: breathing and heart rate pulled out of the ECG, five calibrated models behind a signal-quality gate, and a triage call that reports its own uncertainty.

**research**: On thirty-five held-out nights, CardioBreath reached an AUROC of zero point nine seven two, and flagged every patient with an apnea burden of five or more. It beats both a heart-rate-variability baseline and a raw-ECG neural network.

**outro**: CardioBreath. Sleep apnea screening from a single-lead ECG. It's a triage aid, not a diagnosis: every positive goes on to a sleep study.
