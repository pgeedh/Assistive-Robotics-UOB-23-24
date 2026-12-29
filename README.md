# Assistive Robotics

MSc Robotics, University of Bristol and UWE Bristol (2023-2024)

Coursework on assistive robots for daily living: a group study using the Pepper and TurtleBot 4 robots, and an individual literature review on the ethics of socially assistive robots.

<p align="center"><img src="images/pepper.jpg" width="70%" alt="The Pepper robot with green eyes"/></p>

## Contents

| File | What it is |
|---|---|
| [Group report](Reports%20and%20Presentation/Assistive_Robotics_Group_Report.pdf) | Design of the Pepper and TurtleBot 4 assistive tasks, with hazard analysis |
| [Group presentation](Reports%20and%20Presentation/Assistive_Robotics_Presentaion.pdf) | Slides for the group project |
| [Literature review](Literature_Review/Assistive_Robotics_Assessment_Litreture_Review.pdf) | Ethical, legal and social issues of socially assistive robots |

## The persona: Claudia

Claudia is a fictional persona used to set the requirements. She is 54, lives alone, is partially sighted because of glaucoma, has diabetes and has had a recent fall. Her daughter lives in Australia.

## Group study

The design follows the HARE model (Human, Abilities, Robot, Environment).

**Social assistance with Pepper.** A morning routine built in Choregraphe: Pepper asks how Claudia feels, reminds her to take her medication and leads eye, breathing and seated leg exercises.

<table>
<tr>
<td width="33%"><img src="images/exercise-eyes.jpg" alt="Pepper demonstrating the eye exercise"/></td>
<td width="33%"><img src="images/exercise-breathing.jpg" alt="Pepper demonstrating the breathing exercise"/></td>
<td width="33%"><img src="images/exercise-leg.jpg" alt="Pepper demonstrating the leg raise"/></td>
</tr>
<tr>
<td align="center">Eye exercise</td>
<td align="center">Breathing exercise</td>
<td align="center">Leg raise, mimicked with one arm</td>
</tr>
</table>

![Flow diagram of Pepper's medication reminder and exercise routine](images/flow-pepper.png)

![HARE model for the Pepper task](images/hare-pepper.png)

**Physical assistance with TurtleBot 4.** A design for finding and retrieving household objects, using LiDAR SLAM for navigation, an RGB-D camera with YOLOv9 for object detection, and a manipulator. It is described through flow diagrams, a user interface mock-up and a modified home layout.

![Flow diagram of the TurtleBot 4 medication reminder and object retrieval task](images/flow-turtlebot.png)

![App screen designs: login, home, well-being check, settings and object detection](images/app-screens.png)

**Main limitations.** Pepper's scripted dialogue does not respond to non-verbal cues. Object search affects battery life and waiting time. A robot arm near a partially sighted user needs careful safety measures.

## Literature review

An individual review asking how socially assistive robots can improve lives while protecting autonomy and privacy. It covers data protection, liability, the role of caregivers and the risk of replacing human contact.

## Authors

The group report is by Pruthvi Geedh, Yazan Adi and Moses Adebayo. The literature review is by Pruthvi Geedh.

## About me

I'm **Pruthvi Geedh**, a robotics and physical AI engineer in London. I studied MSc Robotics at the University of Bristol, lead solutions engineering at Neuracore and founded ARTHÉ, an open-source robotics community.

[Website](https://pruthvigeedh.com) · [LinkedIn](https://linkedin.com/in/pruthvigeedh) · [X](https://x.com/pgeedh99) · [Newsletter](https://pruthvigeedh.substack.com)

## Academic integrity

This repository is for learning and reference. Do not submit any of it as your own assessed work. Cite what you use and follow your university's rules on plagiarism, collusion and the use of AI tools. It is not official University of Bristol or UWE Bristol material.

## Licence

[MIT](LICENSE). Figures from third-party sources in the reports remain the property of their owners.
