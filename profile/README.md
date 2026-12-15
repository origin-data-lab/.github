<div align="center">

# Origin Data Lab

### Egocentric data from real paid work, for robot learning

Head-mounted stereo + IMU video of real workers at real commercial sites in Korea and Bangladesh, delivered in LeRobot v3.0 with measured QC.

[**Website**](https://origindatalab.io/?utm_source=github&utm_medium=org_profile&utm_campaign=home) ·
[**Hugging Face**](https://huggingface.co/origin-data-lab) ·
[**Kaggle**](https://www.kaggle.com/origindatalab) ·
[**Field Notes**](https://origindatalab.io/technical-field-notes/?utm_source=github&utm_medium=org_profile&utm_campaign=field_notes) ·
[**LinkedIn**](https://www.linkedin.com/company/origin-data-lab/) ·
[**Contact**](https://origindatalab.io/contact.html?utm_source=github&utm_medium=org_profile&utm_campaign=contact_top)

<br>

<a href="https://huggingface.co/datasets/origin-data-lab/produce-packing-egocentric-stereo-imu-lerobot"><img src="https://huggingface.co/spaces/origin-data-lab/README/resolve/main/assets/hero-produce-packing.jpg" width="640" alt="Head-mounted stereo view of real produce packing: left and right eyes, 3D hand skeletons, head path and task step"></a>

<sub>Real paid work, Yangyang, Korea: left and right eyes, 3D hands from stereo, head path and the current task step.</sub>

</div>

| **40 h** | **0** | **501.6 Hz** | **10** |
|:---:|:---:|:---:|:---:|
| real paid work recorded<br>73 sessions, 19 work days | dropped stereo frames<br>in 1.1 M frames per eye | IMU on the camera clock<br>no gap over 5 ms | technical reports with DOIs<br>every number measured |

---

## Two ways to get data

| | **Buy data we already recorded** | **Order new recordings of your task** |
|---|---|---|
| What | Produce packing at a real workroom in Korea: stereo 2× 1600×1200 at 30 fps, 500 Hz IMU, calibration, LeRobot v3.0 | Your task, recorded at a real workplace in Korea or Bangladesh, same format and QC |
| Price | Free 45-min sample · $300 for 2 h · $1,200 for 9.48 h · $1,600 with 3D hands and head motion | $750 test order (about 2 h), credited in full toward the full order |
| Start | [Free sample and pricing →](https://huggingface.co/datasets/origin-data-lab/produce-packing-egocentric-stereo-imu-lerobot) | [Start a test order →](https://origindatalab.io/contact.html?utm_source=github&utm_medium=org_profile&utm_campaign=test_order) |

Every delivery includes a per-second usable-time report, so you pay for what you can train on and see where the rest went. Faces are anonymized; everyone on camera has given written consent.

---

## Technical field notes

We publish what we measure, including the weak spots. Each note has a write-up on our website and the data and code on GitHub, Hugging Face and Kaggle.

<details>
<summary><b>Usable time and data yield</b> (7 notes) — How much of recorded work video a robot team can actually train on.</summary>

| # | Field note | Data and code |
|---|---|---|
| 08 | [How Much Egocentric Capture Is Usable?](https://origindatalab.io/technical-field-notes/usable-footage-yield-egocentric-capture.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn08) | [GitHub](https://github.com/origin-data-lab/usable-footage-yield-egocentric-capture) · [HF](https://huggingface.co/datasets/origin-data-lab/usable-footage-yield-egocentric-capture) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/egocentric-footage-yield-acceptance-layers) |
| 25 | [How much of 2.6 hours of egocentric work video is usable? A per-second QC index: 85% sharp,…](https://origindatalab.io/technical-field-notes/per-second-usable-time-qc-egocentric-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn25) | [GitHub](https://github.com/origin-data-lab/per-second-usable-time-qc-egocentric-work) · [HF](https://huggingface.co/datasets/origin-data-lab/per-second-usable-time-qc-egocentric-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-egocentric-usable-time-qc) |
| 27 | [Ten working days, every second checked: work gloves halved the usable time, because the…](https://origindatalab.io/technical-field-notes/ten-day-usable-time-qc-work-gloves-vs-bare-hands.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn27) | [GitHub](https://github.com/origin-data-lab/ten-day-usable-time-qc-work-gloves-vs-bare-hands) · [HF](https://huggingface.co/datasets/origin-data-lab/ten-day-usable-time-qc-work-gloves-vs-bare-hands) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-usable-time-qc-gloves-vs-bare) |
| 28 | [Usable hours are not usable clips: how many 10-second clips an hour of real work gives](https://origindatalab.io/technical-field-notes/usable-clip-length-egocentric-work-ten-days.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn28) | [GitHub](https://github.com/origin-data-lab/usable-clip-length-egocentric-work-ten-days) · [HF](https://huggingface.co/datasets/origin-data-lab/usable-clip-length-egocentric-work-ten-days) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-usable-clip-length-10-work-days) |
| 32 | [Measured again two weeks later: usable time was 51.9%, then 50.4%](https://origindatalab.io/technical-field-notes/usable-time-reproducibility-two-weeks-apart-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn32) | [GitHub](https://github.com/origin-data-lab/usable-time-reproducibility-two-weeks-apart-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/usable-time-reproducibility-two-weeks-apart-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-usable-time-qc-reproducibility) |
| 33 | [How long must a pilot be? Usable-time estimates from 10 minutes to 8 hours of real work](https://origindatalab.io/technical-field-notes/how-long-a-pilot-must-be-usable-time-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn33) | [GitHub](https://github.com/origin-data-lab/how-long-a-pilot-must-be-usable-time-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/how-long-a-pilot-must-be-usable-time-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-usable-time-pilot-length) |
| 36 | [Same usable time, half the task: what "usable" seconds of work video actually contain](https://origindatalab.io/technical-field-notes/usable-time-is-not-task-time-activity-check-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn36) | [GitHub](https://github.com/origin-data-lab/usable-time-is-not-task-time-activity-check-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/usable-time-is-not-task-time-activity-check-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-usable-time-vs-task-time) |

</details>

<details>
<summary><b>Hands in egocentric video</b> (7 notes) — Hand visibility, detection with and without gloves, 3D hand skeletons.</summary>

| # | Field note | Data and code |
|---|---|---|
| 07 | [Hand Visibility in Egocentric Video: Detector vs Reality](https://origindatalab.io/technical-field-notes/egocentric-hand-visibility-evaluation.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn07) | [GitHub](https://github.com/origin-data-lab/egocentric-hand-visibility-evaluation) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-hand-visibility-evaluation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/egocentric-hand-visibility-evaluation) |
| 23 | [Hands are in view 75% of the time; an off-the-shelf detector finds a quarter of them:…](https://origindatalab.io/technical-field-notes/egocentric-fisheye-hand-detection-recall-real-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn23) | [GitHub](https://github.com/origin-data-lab/egocentric-fisheye-hand-detection-recall-real-work) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-fisheye-hand-detection-recall-real-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-egocentric-hand-detection-recall) |
| 24 | [3D hand skeletons from a head-mounted stereo pair during real work: hands 28–42 cm away,…](https://origindatalab.io/technical-field-notes/stereo-3d-hand-skeleton-real-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn24) | [GitHub](https://github.com/origin-data-lab/stereo-3d-hand-skeleton-real-work) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-3d-hand-skeleton-real-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-3d-hand-skeleton) |
| 30 | [Bare hands, cotton gloves, black nitrile: a standard hand detector finds 88%, 50% and 4% of…](https://origindatalab.io/technical-field-notes/black-nitrile-gloves-hand-detection-usable-time-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn30) | [GitHub](https://github.com/origin-data-lab/black-nitrile-gloves-hand-detection-usable-time-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/black-nitrile-gloves-hand-detection-usable-time-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-hand-detection-bare-cotton-nitrile) |
| 31 | [Finding gloved hands: an open-vocabulary detector recovers most of the usable time lost to…](https://origindatalab.io/technical-field-notes/finding-gloved-hands-open-vocabulary-detector-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn31) | [GitHub](https://github.com/origin-data-lab/finding-gloved-hands-open-vocabulary-detector-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/finding-gloved-hands-open-vocabulary-detector-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-gloved-hand-detection-yoloe-mediapipe) |
| 34 | [Both hands are in view 90% of the time, not 47%: an automatic hand count misses the second hand](https://origindatalab.io/technical-field-notes/two-hands-in-view-automatic-count-misses-second-hand-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn34) | [GitHub](https://github.com/origin-data-lab/two-hands-in-view-automatic-count-misses-second-hand-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/two-hands-in-view-automatic-count-misses-second-hand-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-two-hands-in-view-detector-vs-checked) |
| 35 | [Where the hands are in a head-mounted 4:3 frame, and why a 16:9 crop should cut the top,…](https://origindatalab.io/technical-field-notes/hand-position-head-mounted-frame-16x9-crop-egocentric.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn35) | [GitHub](https://github.com/origin-data-lab/hand-position-head-mounted-frame-16x9-crop-egocentric) · [HF](https://huggingface.co/datasets/origin-data-lab/hand-position-head-mounted-frame-16x9-crop-egocentric) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-hand-position-16x9-crop-loss) |

</details>

<details>
<summary><b>Stereo + IMU rig validation</b> (12 notes) — Sync, timestamps, calibration, depth and IMU checks on our own capture rig.</summary>

| # | Field note | Data and code |
|---|---|---|
| 03 | [Stereo + IMU Egocentric Capture](https://origindatalab.io/technical-field-notes/stereo-imu-egocentric-sample.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn03) | [GitHub](https://github.com/origin-data-lab/stereo-imu-egocentric-evaluation) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-imu-egocentric-evaluation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/stereo-egocentric-video-imu-evaluation) |
| 04 | [Checking a Stereo Calibration on Ordinary Footage](https://origindatalab.io/technical-field-notes/stereo-calibration-check.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn04) | [GitHub](https://github.com/origin-data-lab/stereo-calibration-validation) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-calibration-validation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/stereo-calibration-validation-for-physical-ai) |
| 09 | [How accurate is stereo depth at hand-work distance? A ruler-referenced check from 25 to 90 cm](https://origindatalab.io/technical-field-notes/stereo-depth-scale-accuracy-working-distance.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn09) | [GitHub](https://github.com/origin-data-lab/stereo-depth-scale-accuracy-working-distance) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-depth-scale-accuracy-working-distance) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-depth-scale-accuracy) |
| 10 | [Can you trust the clocks? Frame, stereo and IMU timing of a stereo+IMU egocentric rig, measured](https://origindatalab.io/technical-field-notes/stereo-imu-timestamp-integrity-camera-imu-alignment.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn10) | [GitHub](https://github.com/origin-data-lab/stereo-imu-timestamp-integrity-camera-imu-alignment) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-imu-timestamp-integrity-camera-imu-alignment) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-imu-timestamp-integrity) |
| 11 | [Is the factory calibration good enough? Independent validation of a fisheye stereo camera…](https://origindatalab.io/technical-field-notes/fisheye-stereo-factory-calibration-independent-validation.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn11) | [GitHub](https://github.com/origin-data-lab/fisheye-stereo-factory-calibration-independent-validation) · [HF](https://huggingface.co/datasets/origin-data-lab/fisheye-stereo-factory-calibration-independent-validation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-fisheye-stereo-calibration-residuals) |
| 12 | [Why your calibration board disappears at 60 cm: measured ChArUco detection limits on a…](https://origindatalab.io/technical-field-notes/charuco-target-design-wide-angle-egocentric-detection-limits.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn12) | [GitHub](https://github.com/origin-data-lab/charuco-target-design-wide-angle-egocentric-detection-limits) · [HF](https://huggingface.co/datasets/origin-data-lab/charuco-target-design-wide-angle-egocentric-detection-limits) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-charuco-detection-limits) |
| 13 | [The wrong calibration file: how we caught a stereo calibration made for a different sensor mode](https://origindatalab.io/technical-field-notes/stereo-calibration-sensor-mode-mismatch-diagnosis.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn13) | [GitHub](https://github.com/origin-data-lab/stereo-calibration-sensor-mode-mismatch-diagnosis) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-calibration-sensor-mode-mismatch-diagnosis) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-calibration-mismatch) |
| 14 | [IMU noise and bias of a stereo+IMU egocentric rig, measured from static recordings](https://origindatalab.io/technical-field-notes/imu-noise-bias-static-characterization-stereo-imu-rig.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn14) | [GitHub](https://github.com/origin-data-lab/imu-noise-bias-static-characterization-stereo-imu-rig) · [HF](https://huggingface.co/datasets/origin-data-lab/imu-noise-bias-static-characterization-stereo-imu-rig) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-static-imu-allan) |
| 18 | [Don't pair stereo frames by their counters: per-session offsets of up to 3,009 frames, true…](https://origindatalab.io/technical-field-notes/stereo-frame-pairing-strobe-counter-offset.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn18) | [GitHub](https://github.com/origin-data-lab/stereo-frame-pairing-strobe-counter-offset) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-frame-pairing-strobe-counter-offset) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-frame-pairing-counter-offset) |
| 20 | [Stable is not the same as correct: the calibration file saved with every recording was for…](https://origindatalab.io/technical-field-notes/recording-folder-calibration-file-resolution-mismatch.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn20) | [GitHub](https://github.com/origin-data-lab/recording-folder-calibration-file-resolution-mismatch) · [HF](https://huggingface.co/datasets/origin-data-lab/recording-folder-calibration-file-resolution-mismatch) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-calibration-file-resolution-check) |
| 22 | [Checking stereo sync from the outside: a flashing monitor puts left and right within 0.15 ms](https://origindatalab.io/technical-field-notes/stereo-sync-external-flash-verification.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn22) | [GitHub](https://github.com/origin-data-lab/stereo-sync-external-flash-verification) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-sync-external-flash-verification) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-sync-external-flash) |
| 26 | [Does the factory stereo calibration still hold after 11 days of head-mounted work? Nine…](https://origindatalab.io/technical-field-notes/factory-stereo-calibration-stability-nine-work-days.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn26) | [GitHub](https://github.com/origin-data-lab/factory-stereo-calibration-stability-nine-work-days) · [HF](https://huggingface.co/datasets/origin-data-lab/factory-stereo-calibration-stability-nine-work-days) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-calibration-stability-9-days) |

</details>

<details>
<summary><b>Real-work capture behaviour</b> (10 notes) — What happens during a real shift: motion blur, view direction, walking, recording integrity, labels.</summary>

| # | Field note | Data and code |
|---|---|---|
| 01 | [Measured Video + IMU Capture Characteristics](https://origindatalab.io/technical-field-notes/video-imu-capture-evaluation.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn01) | [GitHub](https://github.com/origin-data-lab/video-imu-capture-evaluation) · [HF](https://huggingface.co/datasets/origin-data-lab/video-imu-capture-evaluation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-video-imu-capture-evaluation) |
| 02 | [Egocentric RGB + IMU Task Sample](https://origindatalab.io/technical-field-notes/egocentric-rgb-imu-task-sample.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn02) | [GitHub](https://github.com/origin-data-lab/egocentric-rgb-imu-sample) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-rgb-imu-sample) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-egocentric-rgb-imu-evaluation-sample) |
| 05 | [Keystep Annotation for Egocentric Robot-Learning Data](https://origindatalab.io/technical-field-notes/keystep-annotation-egocentric-robot-learning.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn05) | [GitHub](https://github.com/origin-data-lab/egocentric-keystep-annotation) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-keystep-annotation) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/egocentric-keystep-boundary-motion-evaluation) |
| 06 | [How Head Rotation Blurs Egocentric Video](https://origindatalab.io/technical-field-notes/motion-blur-egocentric-video.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn06) | [GitHub](https://github.com/origin-data-lab/egocentric-motion-blur-gyro-vs-sharpness) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-motion-blur-gyro-vs-sharpness) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/egocentric-motion-blur-gyro-vs-sharpness) |
| 15 | [How much does head motion blur egocentric video? Measured over 2 h 25 min of real work](https://origindatalab.io/technical-field-notes/egocentric-head-motion-blur-budget-real-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn15) | [GitHub](https://github.com/origin-data-lab/egocentric-head-motion-blur-budget-real-work) · [HF](https://huggingface.co/datasets/origin-data-lab/egocentric-head-motion-blur-budget-real-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-egocentric-head-motion-blur) |
| 16 | [Does the data hold up over a real shift? Recording integrity and calibration over 2 h 25…](https://origindatalab.io/technical-field-notes/real-work-session-recording-integrity-calibration-holdup.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn16) | [GitHub](https://github.com/origin-data-lab/real-work-session-recording-integrity-calibration-holdup) · [HF](https://huggingface.co/datasets/origin-data-lab/real-work-session-recording-integrity-calibration-holdup) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-long-session-stereo-integrity) |
| 17 | [Where does a head-mounted camera point during real work? View direction, hands and…](https://origindatalab.io/technical-field-notes/head-mounted-camera-view-direction-real-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn17) | [GitHub](https://github.com/origin-data-lab/head-mounted-camera-view-direction-real-work) · [HF](https://huggingface.co/datasets/origin-data-lab/head-mounted-camera-view-direction-real-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-head-mounted-camera-view-direction) |
| 19 | [Four days of real work, 8.9 hours, 957,336 stereo frames: does a head-mounted stereo+IMU…](https://origindatalab.io/technical-field-notes/four-day-real-work-stereo-imu-consistency.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn19) | [GitHub](https://github.com/origin-data-lab/four-day-real-work-stereo-imu-consistency) · [HF](https://huggingface.co/datasets/origin-data-lab/four-day-real-work-stereo-imu-consistency) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-four-day-stereo-imu-consistency) |
| 21 | [Head pose from stereo alone during real work: rotation checked against the gyroscope,…](https://origindatalab.io/technical-field-notes/stereo-visual-odometry-head-pose-imu-validation-real-work.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn21) | [GitHub](https://github.com/origin-data-lab/stereo-visual-odometry-head-pose-imu-validation-real-work) · [HF](https://huggingface.co/datasets/origin-data-lab/stereo-visual-odometry-head-pose-imu-validation-real-work) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-stereo-vo-checked-with-imu) |
| 29 | [How much of a real workday is walking? The IMU says 6%, in 73 short trips an hour](https://origindatalab.io/technical-field-notes/walking-vs-standing-real-workday-imu.html?utm_source=github&utm_medium=org_profile&utm_campaign=fn29) | [GitHub](https://github.com/origin-data-lab/walking-vs-standing-real-workday-imu) · [HF](https://huggingface.co/datasets/origin-data-lab/walking-vs-standing-real-workday-imu) · [Kaggle](https://www.kaggle.com/datasets/origindatalab/odl-walking-vs-standing-real-workday-imu) |

</details>

**[→ All field notes on origindatalab.io](https://origindatalab.io/technical-field-notes/?utm_source=github&utm_medium=org_profile&utm_campaign=field_notes_all)** · **[→ Physical AI glossary](https://origindatalab.io/glossary.html?utm_source=github&utm_medium=org_profile&utm_campaign=glossary)**

---

## Other public references

- **[Real-world data operations](https://github.com/origin-data-lab/real-world-data-operations)**: the lifecycle of one multimodal capture session, from task spec to delivery
- **[Privacy processing demo](https://github.com/origin-data-lab/privacy-processing-demo)**: face anonymization with human verification
- **[Dhaka street and traffic video](https://huggingface.co/datasets/origin-data-lab/bangladesh-urban-traffic-free-sample-v2)**: real mixed traffic from Bangladesh, anonymized

## How a project runs

| 1. Specify | 2. Set up | 3. Capture | 4. Validate | 5. QC and privacy | 6. Deliver |
|---|---|---|---|---|---|
| Task, environment, viewpoint, sensors, acceptance criteria | Site, permissions, consent, calibration | Real work, stereo or phone video, IMU, metadata | Frame and IMU integrity, sync, calibration | Per-second usable time, anonymization, recapture | LeRobot v3.0 or your schema, with the QC report |

---

<div align="center">

**OriginDataLab Co., Ltd.** · Yangyang, Gangwon, South Korea · founder@origindatalab.io

NVIDIA Inception · AWS Activate · Microsoft for Startups · Google for Startups

[**Talk to us about your data →**](https://origindatalab.io/contact.html?utm_source=github&utm_medium=org_profile&utm_campaign=contact_bottom)

</div>
