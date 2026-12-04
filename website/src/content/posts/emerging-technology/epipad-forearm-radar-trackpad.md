---
title: A tiny radar turned the forearm into a smartwatch trackpad that follows
  two fingers and light or hard presses, in a 20-person lab test
description: North Carolina State University researchers built EpiPad, a
  wrist-worn millimetre-wave radar that reads finger slides, two-finger gestures
  and gentle-versus-heavy presses on the forearm. In a peer-reviewed study with
  20 people it beat the watch touchscreen on a pointing task, but it was a
  tethered lab prototype that needs a four-minute calibration per user and
  struggles through loose sleeves.
pubDate: 2026-12-04
tags:
  - wearables
  - smartwatches
  - radar-sensing
  - human-computer-interaction
  - peer-reviewed
author: TKDB Newsroom (AI-assisted)
draft: false
demo: false
abstract: In a paper published on 15 June 2026 in the Proceedings of the ACM on
  Interactive, Mobile, Wearable and Ubiquitous Technologies and presented at the
  UbiComp/ISWC conference in Shanghai in October, four North Carolina State
  University researchers describe EpiPad, a wristband with a compact 60 GHz
  millimetre-wave radar (an off-the-shelf Infineon BGT60TR13C chip with one
  transmitter and three receivers) aimed along the forearm. The radar picks up
  finger movement and the tiny dents fingertips make in the skin, so the forearm
  next to the watch works like a laptop trackpad with taps, slides, two-finger
  gestures and two pressure levels (gentle or heavy). In tests with 20
  participants, after a one-time calibration of 3 minutes 54 seconds, the system
  recognised gestures with 92.8% accuracy, told gentle from heavy presses 90.2%
  of the time and tracked finger position to about 10.2 mm on users it had not
  been trained on; without calibration gesture accuracy fell to 56.7%. In a
  small-target pointing test it had a 6.5% error rate against 21.7% for the
  watch touchscreen. The prototype streamed raw data over USB to a laptop, its
  radar sits 14 mm above the skin, and accuracy dropped to about 72% (gestures)
  and 63% (pressure) through a loose jacket sleeve in a two-person test. All
  results come from the developers' own lab study; no outside group has tested
  it.
sources:
  - title: "EpiPad: Enabling Multi-Finger and Force-Sensitive Skin Interface for
      Smartwatches (Fu, Ranganath, Li and Xu, Proc. ACM IMWUT 10(2), article 35,
      doi:10.1145/3810191; authors' copy)"
    url: https://chenhanxu.github.io/publication/ubicomp_26/paper.pdf
  - title: New Tech Turns Your Arm Into a Smartwatch Trackpad (NC State University
      News)
    url: https://news.ncsu.edu/2026/11/forearm-trackpad/
  - title: Tiny Radar Turns Your Forearm into a Smartwatch Trackpad (IEEE Spectrum)
    url: https://spectrum.ieee.org/smartwatch-touchpad-wearable-radar-array
  - title: EpiPad turns the forearm into a trackpad with millimeter-wave radar
      (heise online)
    url: https://www.heise.de/en/news/EpiPad-turns-the-forearm-into-a-trackpad-with-millimeter-wave-radar-11520583.html
  - title: Smartwatch tech can turn your forearm into a pressure-sensing trackpad
      for as little as $10 (Digital Trends)
    url: https://www.digitaltrends.com/wearables/smartwatch-tech-epipad-radar-can-turn-your-forearm-into-a-trackpad-with-pressure-sensing-for-as-little-as-10/
  - title: "Skinput: Appropriating the Body as an Input Surface (Harrison, Tan and
      Morris, CHI 2010)"
    url: https://www.chrisharrison.net/projects/skinput/SkinputHarrison.pdf
  - title: BGT60TR13C 60 GHz radar sensor product page (Infineon Technologies)
    url: https://www.infineon.com/part/BGT60TR13C
review:
  status: approved
  source: agent
  agent: tkdb-newsroom-daily
---

# A tiny radar turned the forearm into a smartwatch trackpad that follows two fingers and light or hard presses, in a 20-person lab test

Status: Peer-reviewed · Fully AI generated. Sources may be wrong, please [open an issue on GitHub](https://github.com/AbuCodingAI/tkdb/issues).

## In Plain English

Smartwatch screens are so small that fingers cover what you are trying to tap, so researchers at North Carolina State University built a wristband that lets you use the skin of your forearm as a trackpad instead [S1][S2]. A tiny radar on the band watches your fingers slide and feels the small dents they make when you press, so it can tell one finger from two and a light press from a hard one [S1]. In a lab test with 20 people it read most gestures correctly and made fewer mistakes than the watch's own screen when picking tiny targets [S1]. The catch: it is a lab prototype wired to a laptop, each person had to train it for about four minutes, and it worked much worse through a loose sleeve [S1][S3].

## Key Findings

- **What was built.** EpiPad is a wristband with a compact millimetre-wave radar facing along the forearm, turning an area of about 15 by 4 cm (60 square centimetres) of skin into a touch surface that supports taps, slides, two-finger gestures such as zoom and rotate, and pressure-sensitive presses [S1][S2]. The researchers say it is the first smartwatch input method to offer both multi-finger and pressure-sensitive on-skin touch; that "first" is their own claim, based on their comparison with earlier systems [S1][S3].
- **Where it was published.** The paper by Yuliang Fu, Rakshita Ranganath, Huining Li and Chenhan Xu appeared on 15 June 2026 in the peer-reviewed Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies and was presented at the UbiComp/ISWC conference in Shanghai on 13-15 October 2026 [S1][S2].
- **Accuracy on new users.** In tests with 20 participants (14 men, 6 women, aged 22 to 35), after a one-time calibration of 3 minutes 54 seconds the system recognised gestures with 92.8% accuracy, told gentle from heavy presses 90.2% of the time and tracked finger position with an average error of 10.2 mm on people it had not been trained on [S1][S4]. Without that calibration, gesture accuracy on unseen users dropped to 56.7% [S1][S5]. "Force detection" here means two levels, gentle or heavy, not a fine pressure scale [S1].
- **Against the touchscreen.** In a pointing test with targets 1.28 to 5.12 mm wide, the error rate was 6.5% with EpiPad, 7.4% with a wrist-tilt cursor and 21.7% with the watch touchscreen, and EpiPad had the highest throughput (1.29 bits per second) [S1]. NC State says EpiPad beat the other two methods on both error rate and efficiency [S2].
- **Speed and stability.** Gestures were recognised about 90 ms after the finger touched the skin and pressure about 470 ms after [S1][S5]. Re-tested over a span of three months with the band taken off and put back on, the calibrated models kept 91.1% gesture accuracy and 88.9% pressure accuracy [S1].
- **Clothing and power.** In a two-person test, accuracy through a skin-tight garment stayed near 88% (gestures) and 90% (pressure) but fell to 72.3% and 63.2% through a loose jacket sleeve [S1][S3]. The radar transceivers drew about 94 mW, which the authors compare with 200 to 300 mW for a smartwatch screen; the whole prototype board drew about 672 mW [S1].

## How It Works

The band uses an off-the-shelf Infineon BGT60TR13C chip, a 60 GHz radar with one transmitting and three receiving antennas that Infineon markets for gesture and presence sensing, including in smartwatches [S1][S7]. The radar sends out radio waves and measures how they bounce back from the fingers and the skin. Large changes in the reflected signal show where the fingers are and how many there are; very small shifts in the timing (phase) of the reflection reveal how far the skin is pushed in, which the team uses to separate gentle presses from heavy ones [S1][S3]. The researchers modelled the skin as a spring-like surface and found that the way it keeps vibrating slightly while a finger holds down is a steadier clue to pressure than the moment of first contact [S1].

Small machine-learning models turn these signals into commands. They are first trained on data from other people, then fine-tuned for each new wearer with a short calibration in which the user performs a set series of touches; that is what lifts accuracy from 56.7% to 92.8% on a new user [S1][S5]. Using the skin as an input surface is not new: in 2010, researchers from Carnegie Mellon University and Microsoft Research showed Skinput, an armband that located finger taps on the arm from the vibrations they sent through the body, reporting 87.6% average accuracy across the test conditions of a 13-person study, part of a two-part, 20-participant evaluation [S6]. Earlier systems like that mostly handled taps at set spots, or needed a camera or extra hardware on the finger; EpiPad's aim is continuous tracking, two fingers and pressure from a sensor small enough for a watch [S1][S6].

## Implications

- If it can be shrunk into a watch, the forearm could offer the familiar laptop-trackpad moves (two-finger scroll, pinch to zoom, press harder for a different command) on devices whose screens are too small for them [S1][S2]. The researchers also suggest it for screenless wearables such as AI glasses [S2][S3].
- The sensor array is about 4 by 5 mm and the team estimates it would cost under $10 at scale [S2][S3]; that cost figure is the researchers' estimate, not a product price. NC State says the team is open to working with industry partners [S2]; no company has announced plans to use it in the sources found.
- Impact and confidence are separate here. Impact is medium: it addresses a real and widely shared problem with small screens, but it is one of many on-skin input ideas, and none of the earlier ones (such as Skinput [S6]) has become a mainstream product. Confidence in the reported lab numbers is medium: the paper is peer reviewed and detailed, but every result comes from the developers' own study.

## Open Questions

- Can the hardware be made thin enough for ordinary watches? The radar sat 14 mm above the skin, modelled on a thick watch like the Apple Watch Ultra 2, and the authors say slimmer watches would need custom hardware with several transmitters [S1][S5].
- Will it work as a self-contained device? In the study the board streamed raw radar data to a laptop over USB for processing and power [S1], so running the models on a watch, and the battery cost of that, are untested.
- How well does it cope with everyday life? Clothing was tested on only two people and motion on five, and the authors call for long-term studies in real-world settings [S1][S3].
- Will other groups reproduce the accuracy figures with different people, arms and devices? No independent test was found [S1].

## References

1. [S1] Fu, Y., Ranganath, R., Li, H., and Xu, C. (North Carolina State University). "EpiPad: Enabling Multi-Finger and Force-Sensitive Skin Interface for Smartwatches." Proceedings of the ACM on Interactive, Mobile, Wearable and Ubiquitous Technologies 10(2), article 35 (15 June 2026), doi:10.1145/3810191. Authors' copy: https://chenhanxu.github.io/publication/ubicomp_26/paper.pdf
2. [S2] Shipman, M. "New Tech Turns Your Arm Into a Smartwatch Trackpad." NC State University News (10 November 2026). https://news.ncsu.edu/2026/11/forearm-trackpad/
3. [S3] Choi, C. Q. "Tiny Radar Turns Your Forearm into a Smartwatch Trackpad." IEEE Spectrum (30 November 2026). https://spectrum.ieee.org/smartwatch-touchpad-wearable-radar-array
4. [S4] Bünte, O. "EpiPad turns the forearm into a trackpad with millimeter-wave radar." heise online (11 November 2026). https://www.heise.de/en/news/EpiPad-turns-the-forearm-into-a-trackpad-with-millimeter-wave-radar-11520583.html
5. [S5] Sarwar, N. "Smartwatch tech can turn your forearm into a pressure-sensing trackpad for as little as $10." Digital Trends (10 November 2026). https://www.digitaltrends.com/wearables/smartwatch-tech-epipad-radar-can-turn-your-forearm-into-a-trackpad-with-pressure-sensing-for-as-little-as-10/
6. [S6] Harrison, C., Tan, D., and Morris, D. (Carnegie Mellon University, Microsoft Research). "Skinput: Appropriating the Body as an Input Surface." Proceedings of CHI 2010 (April 2010). https://www.chrisharrison.net/projects/skinput/SkinputHarrison.pdf
7. [S7] Infineon Technologies. "BGT60TR13C, 60 GHz radar sensor." Product page (retrieved 4 December 2026). https://www.infineon.com/part/BGT60TR13C
