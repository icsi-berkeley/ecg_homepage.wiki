Contact: seantrott at icsi.berkeley.edu
Contact: vivek.raghuram at berkeley.edu

***

# Getting Started

Check out the [getting started page](https://github.com/icsi-berkeley/ecg_homepage/wiki/Getting-Started) for tips on what repositories you'll need for different purposes.

**Disclaimer**: Our system does rely on several other software packages. All system requirements are listed in the respective repositories. Although we've added installation instructions and tips on getting things compatible, we cannot control for version skew / software rot that occurs after the writing of this tutorial. 

# About

Natural Language Understanding (NLU) refers to the machine comprehension of language without human intervention; the machine receives language as input, and produces some action as output. The type of action ranges from robots carrying out a task [(Trott, Appriou, Feldman, & Janin, 2015)](ftp://ftp.icsi.berkeley.edu/pub/feldman/AI-HRI.pdf) to a machine performing metaphor analysis and inference about economic policies [(Narayanan 1997)](http://www1.icsi.berkeley.edu/~snarayan/thesis.pdf). 

We have devolped a general, modular system for natural language understanding (see below). The **language-side** (left-hand side) receives language as input, and produces a structured semantic representation of language called an **n-tuple**. This **n-tuple** is sent to the **action-side** (right-hand side), which uses it to carry out some sort of task for a given application. Although the nature of the task (and the corresponding API call) is dependent on the application, we believe the system is generalizable across domains, and can be retargeted with minimal additions to the **language-side**. 

![System Architecture](https://github.com/icsi-berkeley/homepage/blob/master/docs/diagram.png)

## Papers

* [Integration-Friendly System for Natural Language Understanding](https://github.com/icsi-berkeley/ecg_homepage/blob/master/docs/EppeEtAl2016_ApplicationNLU.pdf)  
* [Exploiting Deep Semantics for HRI](https://github.com/icsi-berkeley/ecg_homepage/blob/master/docs/EppeEtAl2-16_ExploitingDeepSemantics.pdf)  
* [Recognizing Intentions from Natural Language](https://github.com/icsi-berkeley/ecg_homepage/blob/master/docs/TrottEtAl2016_Intentions.pdf)  
* [Natural Language Understanding and Communication for Multi-Agent Systems](ftp://ftp.icsi.berkeley.edu/pub/feldman/AI-HRI.pdf)
* [Natural Language for Human Robot Interaction](https://www.icsi.berkeley.edu/pubs/ai/naturallanguage15.pdf)

**NOTE**: Some of the papers use slightly different terminology and system diagrams, but the underlying structure and system flow is the same. For example, we are moving towards using the word "ActSpec" (Action Specification) instead of "n-tuple", since it is more informative, but the function is the same.

# Policies

If you make a change to the core API, and think it should be integrated into the framework, please submit a pull request, and the repository owner can review it.

# Tutorials

* [Text-based Robot Demo](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Text-Based-Demo)
* [Morse Robot Demo](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Morse-Demo)  
* [ROS Robot Demo](https://github.com/icsi-berkeley/ecg_robot_code/wiki/Tutorial:-Ros-Demo)    
* ECG Workbench tutorial (TBD)

# ECG Framework

* [Repository link](https://github.com/icsi-berkeley/ecg_framework_code)
* [Wiki link](https://github.com/icsi-berkeley/ecg_framework_code/wiki)

# ECG Grammars

* [Repository link](https://github.com/icsi-berkeley/ecg_grammars)
* [Wiki link](https://github.com/icsi-berkeley/ecg_grammars/wiki)

# ECG Workbench

* [Repository link](https://github.com/icsi-berkeley/workbench-release)
* [Wiki link](https://github.com/icsi-berkeley/workbench-release/wiki)

# ECG Robot Demo

* [Repository link](https://github.com/icsi-berkeley/ecg_robot_code)
* [Wiki link](https://github.com/icsi-berkeley/ecg_robot_code/wiki)

# FrameNet

We have also collaborated with the folks at FrameNet (https://framenet.icsi.berkeley.edu/fndrupal/) to build a system that can automatically hypothesize ECG constructions and schemas from FrameNet data. 

* [Repository Link](https://github.com/icsi-berkeley/framenet)
* [Querying Tutorial Link](https://github.com/icsi-berkeley/framenet/wiki/FrameNet-Querying-Tutorial)
* FrameNet+ECG (Tutorial TBD, some documentation in code)

