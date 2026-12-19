## Real-Time Indian Sign Language Recognition
A browser-based system that a team teaches its own Indian Sign Language (ISL) signs with a few short clips, recognizes those signs in real time from a webcam or phone camera, and signs back through a 3D avatar from typed or spoken sentences in English, Tamil, Hindi, Telugu and Malayalam.

> Live site: **https://signs.signbridgeco.xyz** · Code: [`code/`](code/) (detailed technical README inside: [`code/README.md`](code/README.md))

## About
<!--Detailed Description about the project-->
Most sign-language recognizers are neural networks trained once on a large dataset with a fixed list of signs. They work poorly for a person's own way of signing, for regional ISL variants, and for gestures a group has agreed among themselves; adding a single new sign means collecting hundreds of clips and retraining on a GPU. Deaf–hearing communication also needs the reverse direction, from text or speech to sign, which most recognizers do not offer.

Real-Time Indian Sign Language Recognition takes a personal, few-shot approach. Each user records a sign three times in the browser; Google MediaPipe extracts 33 body points, 21 points per hand and 52 face-expression scores per frame (278 numbers) on the device, and the server stores these features together with the clip under the user's account. A **reliability gate** checks every clip before it is kept (hands and body tracked, real movement, consistency with the other clips of that sign), so poor recordings never pollute the vocabulary. Recognition compares a new clip with **every teammate's examples** using body-relative Dynamic Time Warping (shoulder-centred, scale- and aspect-corrected), scores each sign by its two nearest examples, and answers honestly in three bands — *match*, *"Was this X?"* or *not recognized* — instead of always guessing. Every Yes/No answer becomes a new training example immediately, so the system keeps learning in use.

A **Live mode** segments continuous signing automatically (a sign starts after 140 ms of motion and ends after a 300 ms pause) and recognizes each sign while the person keeps signing. **Show a sign** turns a typed or spoken sentence in any of the five languages into ISL: a rule-based grammar layer keeps only the words the team has taught, drops the words ISL leaves out, orders the signs ISL-style (time words first, verbs last), and a three.js avatar replays motions recorded from real signers of the INCLUDE dataset for 99 signs. The same grammar layer offers sentence suggestions for a recognized sign in the user's language ("good" → *I am good* / *நான் நன்றாக இருக்கிறேன்* / *मैं अच्छा हूँ*), which can be spoken aloud.

The system runs entirely on free infrastructure: a static site plus one Python serverless function on Vercel and a Supabase project for authentication, the example table (row-level security) and a private clip bucket. Each teammate sees only their own clips, while recognition benefits from everyone's. A reference account preloaded with about 770 examples of 108 standard ISL signs from the INCLUDE dataset lets a new team start with a working vocabulary.

## Features
<!--List the features of the project as shown below-->
- **Few-shot personal teaching:** a sign becomes recognizable after 3 clips of 2.5 s; no training run, no GPU, usable immediately.
- **Reliability gate on every clip:** hands/body tracked, real movement, consistency with the sign's other clips; doubtful clips need the user's OK, bad clips are rejected with the reason.
- **Honest three-band recognition:** match (distance < 0.45 and a lead of 0.08 over the runner-up), "Was this X?" (< 0.80), or not recognized, with the confidence and the ranking of nearest signs shown.
- **Learning from use:** Yes / No / "It was this" answers are saved as new examples at once and used by the whole team's next recognition.
- **Camera-independent matching:** shoulder-centred, shoulder-width-scaled, aspect-ratio-corrected features with rest-frame trimming, so phone portrait and laptop webcam clips compare fairly.
- **Live mode:** continuous signing with automatic segmentation (90 ms sampling, 140 ms start, 300 ms pause, 0.45–3.2 s segments), word chips with confirm/correct buttons, optional speech and a picture-in-picture avatar.
- **Show a sign:** typed or spoken sentences → signs in ISL order; untaught words and fillers are greyed out, never guessed; 3D avatar driven by 99 recorded signer motions, teammates' clips as fallback; slow-motion playback.
- **Five languages:** English, Tamil, Hindi, Telugu, Malayalam for words, voice input (browser speech recognition) and speech output (browser voices, English fallback); input accepted in native script or Latin letters (*vanakkam nandri*, *mujhe bus chahiye*).
- **Rule-based grammar:** 110-word five-language dictionary with word types, pronouns and verbs; sentence → signs parsing with case-ending stripping; signs → present-tense sentence suggestions with SOV order, case endings, verb and Hindi gender agreement.
- **Sign types:** *my way of an ISL sign* vs *my own custom gesture*, kept separate so a custom gesture is never presented as standard ISL; optional word type for signs outside the dictionary.
- **Team accounts with privacy:** one account per person; own clips and sign list visible only to the owner; recognition uses everyone's examples; clips served through short-lived signed links.
- **Browser-side vision:** MediaPipe runs on the device (GPU with CPU fallback); only 278 numbers per frame leave the browser when recognizing.
- **Free, serverless deployment:** Vercel Python function + Supabase free tier, daily keep-alive cron, cold-start mitigations; 90 offline automated tests and admin tools (import, rename/merge, accuracy tuning, motion export).

## Requirements
<!--List the requirements of the project as shown below-->
* Operating System: any 64-bit OS with a modern browser; the development tooling was run on Windows 10/11 and Ubuntu 22.04.
* Browser: Google Chrome or Microsoft Edge (WebGL/WebGPU for MediaPipe, Web Speech API for voice input and output); Android and iOS browsers work for camera and avatar.
* Hardware: a laptop webcam or phone camera; no GPU required (MediaPipe runs in the browser, matching runs on a CPU function).
* Development Environment: Python 3.10 or later with FastAPI, NumPy, pydantic and python-multipart; Node.js 18+ only for the optional headless-browser UI checks.
* Vision Library: Google MediaPipe Tasks Vision 0.10.14 in the browser (pose landmarker, hand landmarker, face landmarker with blendshapes); MediaPipe Python for the original laptop engine.
* Matching Method: Dynamic Time Warping over 278-dimensional body-relative features (NumPy implementation, no deep-learning framework needed at run time).
* 3D Avatar: three.js 0.160 (ES modules, RoomEnvironment lighting) with motion files exported from the INCLUDE dataset.
* Cloud Services: Vercel (Python serverless function, static hosting, cron) and Supabase (Auth, PostgreSQL with row-level security, Storage bucket), both on free plans.
* Dataset: INCLUDE Indian Sign Language dataset (Sridhar et al., ACM Multimedia 2020, CC BY 4.0) for the reference vocabulary and avatar motions.
* Version Control: Git and GitHub for collaborative development; GitHub Actions runs the test suite.
* IDE and Testing: Visual Studio Code; pytest (90 offline tests with simulated MediaPipe and Supabase).

## System Architecture
<!--Embed the system architecture diagram as shown below-->

![System architecture](img/system_architecture.png)

![Recognition pipeline](img/recognition_pipeline.png)

### Flowcharts

#### Flowchart 1 – Using the system
![Flowchart 1 - Using the system](img/flowchart1_using_the_system.png)

#### Flowchart 2 – Teaching a sign (reliability gate)
![Flowchart 2 - Teaching a sign](img/flowchart2_teach_a_sign.png)

#### Flowchart 3 – Recognizing a sign and learning from the answer
![Flowchart 3 - Recognizing a sign](img/flowchart3_recognize_and_learn.png)

#### Flowchart 4 – Live mode (continuous signing)
![Flowchart 4 - Live mode](img/flowchart4_live_mode.png)

#### Flowchart 5 – Show a sign (text or speech to ISL)
![Flowchart 5 - Show a sign](img/flowchart5_show_a_sign.png)

## Output

<!--Embed the Output picture at respective places as shown below as shown below-->
#### Output1 - Teaching a sign (the clip passes the reliability gate and is saved)

![Output1 - Teach a sign](img/output1_teach_a_sign.jpg)

#### Output2 - Recognizing a sign (verdict, confidence and ranking of the nearest signs)

![Output2 - Recognize](img/output2_recognize.jpg)

#### Output3 - Show a sign in Tamil (word chips, voice button and the 3D avatar on the live site)

![Output3 - Show a sign in Tamil](img/output3_show_a_sign_tamil.png)

#### Output4 - The avatar signing a typed Tamil sentence (captions grey out words that are not signed)

![Output4 - Avatar with captions](img/output4_avatar_captions.jpg)

#### Output5 - Live mode detecting a sign while the person keeps signing

![Output5 - Live mode](img/output5_live_mode.jpg)

Detection Accuracy (measured, see `code/docs/accuracy.md`):
- Team clips, body-relative metric: **88 %** correct (up from 75 % with the plain metric); new signers 54–81 % (up from 29–44 %).
- INCLUDE reference set, 108 signs, cross-signer: **71 %** top-1, with only **2.5 %** of untaught signs wrongly accepted.
- Sign-language-to-text latency: about 0.7 s to recognize a clip and 1.3 s to gate and save one on a laptop CPU; the cloud function answers in well under a second once warm.
- Automated checks: 90 tests pass (features, gate, DTW, decision bands, API, languages and grammar).

Note: these figures come from a small team of signers and the public INCLUDE dataset; they will change as more signers add clips (`code/cloud/tune.py` re-measures them).

## Results and Impact
<!--Give the results and impact as shown below-->
The system lets a group of Deaf and hearing users build a working ISL recognizer for their own signs in minutes rather than weeks: three clips make a sign usable, the reliability gate keeps the vocabulary clean, and the three-band answer with a shown ranking tells users when the system is unsure instead of misleading them. On the team's real clips the body-relative matching reaches 88 % and recognizes new signers at 54–81 % without any of their own clips; cross-signer accuracy on 108 standard INCLUDE signs is 71 % with 2.5 % false accepts, and every correction made in use raises these numbers further.

Because the vision model runs in the browser and the server only matches 278-number features, the whole service runs on free hosting with no GPU and nothing to install — a phone is enough. Two-way communication is covered: signs become text and speech in five Indian-market languages, and typed or spoken sentences become ISL through an avatar that moves the way real signers did. The personal, teachable design, the honest rejection behaviour and the privacy model (own clips private, recognition shared) make the project a practical foundation for assistive communication in classrooms, hostels and workplaces, and a base for future work on fluent sentence-level signing, facial grammar for the avatar and large-scale validation with native ISL users.

## Articles published / References
1. H. Sakoe and S. Chiba, "Dynamic programming algorithm optimization for spoken word recognition," *IEEE Transactions on Acoustics, Speech, and Signal Processing*, vol. 26, no. 1, pp. 43–49, 1978. (Dynamic Time Warping used for matching.)
2. C. Lugaresi et al., "MediaPipe: A Framework for Building Perception Pipelines," arXiv:1906.08172, 2019.
3. V. Bazarevsky, I. Grishchenko, K. Raveendran, T. Zhu, F. Zhang and M. Grundmann, "BlazePose: On-device Real-time Body Pose tracking," arXiv:2006.10204, 2020.
4. F. Zhang, V. Bazarevsky, A. Vakunov, A. Tkachenka, G. Sung, C.-L. Chang and M. Grundmann, "MediaPipe Hands: On-device Real-time Hand Tracking," arXiv:2006.10214, 2020.
5. I. Grishchenko, A. Ablavatski, Y. Kartynnik, K. Raveendran and M. Grundmann, "Attention Mesh: High-fidelity Face Mesh Prediction in Real-time," arXiv:2006.10962, 2020.
6. A. Sridhar, R. G. Ganesan, P. Kumar and M. Khapra, "INCLUDE: A Large Scale Dataset for Indian Sign Language Recognition," *Proceedings of the 28th ACM International Conference on Multimedia*, 2020, doi:10.1145/3394171.3413528.
7. D. Li, C. Rodriguez, X. Yu and H. Li, "Word-level Deep Sign Language Recognition from Video: A New Large-scale Dataset and Methods Comparison," *IEEE Winter Conference on Applications of Computer Vision (WACV)*, 2020.
8. O. Vinyals, C. Blundell, T. Lillicrap, K. Kavukcuoglu and D. Wierstra, "Matching Networks for One Shot Learning," *Advances in Neural Information Processing Systems (NeurIPS)*, 2016.
9. J. Snell, K. Swersky and R. Zemel, "Prototypical Networks for Few-shot Learning," *Advances in Neural Information Processing Systems (NeurIPS)*, 2017.
10. S. Jiang, B. Sun, L. Wang, Y. Bai, K. Li and Y. Fu, "Skeleton Aware Multi-modal Sign Language Recognition," *IEEE/CVF CVPR Workshops*, 2021.
11. N. C. Camgoz, O. Koller, S. Hadfield and R. Bowden, "Sign Language Transformers: Joint End-to-end Sign Language Recognition and Translation," *IEEE/CVF CVPR*, 2020.
12. Z. Liu, J. Ning, Y. Cao, Y. Wei, Z. Zhang, S. Lin and H. Hu, "Video Swin Transformer," *IEEE/CVF CVPR*, 2022.
13. O. Koller, "Quantitative Survey of the State of the Art in Sign Language Recognition," arXiv:2008.09918, 2020.
