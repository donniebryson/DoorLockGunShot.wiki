# Introduction
This is starting research to help keep school children safe by assisting companies create door locks that are triggered by a gunshot. This is more difficult than expected and while the potential for good is high there is also the potential for horrible mistakes to be made. For example, a loud explosion with a fire at a school could leave the children locked inside the building. 

# Repositories of Audio of Gunshots
* [Gunshot Audio Forensics Dataset](http://cadreforensics.com/audio/)
* [Google Research ML Data](https://research.google.com/audioset/dataset/gunshot_gunfire.html)
* [Outline of the Grants for the Research](https://www.ojp.gov/pdffiles1/nij/grants/251608.pdf)
* [Shot Spotter Gun Shots](https://opendata.dc.gov/datasets/DCGIS::shot-spotter-gun-shots/about)
# Articles on Audio Detection of Gunshots
* [Sound of guns: digital forensics of gun audio samples meets artificial intelligence](https://link.springer.com/article/10.1007/s11042-022-12612-w)
* [Article above in full as pdf](https://arxiv.org/pdf/2004.07948.pdf)
* [GUNFIRE OR PLASTIC BAG POPPING? TRAINED COMPUTER KNOWS THE DIFFERENCE](https://www.fau.edu/newsdesk/articles/gunshot-detection-study)
* [SHOTSPOTTER: IMPACT AND USE POLICY](https://www1.nyc.gov/assets/nypd/downloads/pdf/public_information/post-final/shotspotter-nypd-impact-and-use-policy_4.9.21_final.pdf)
* [Gunshot Audio Recordings](https://www.montana.edu/rmaher/gunshots/index.html)
* [List of Research by Robert Maher, Ph.D. which is pretty extensive on the subject. ](https://www.montana.edu/rmaher/research.html)
* [Improving efficiency and reliability of gunshot detection systems](https://ieeexplore.ieee.org/document/6637700)
* [Impulsive sound detection and gunshot recognition](https://ieeexplore.ieee.org/document/7129872)
* [Gunshot noise detection using zero phase technique](https://ieeexplore.ieee.org/document/7111608)
* [An embeddable algorithm for gunshot detection](https://ieeexplore.ieee.org/document/8052862)
* [Implementation of developed gunshot detection algorithm on TMS320C6713 processor](https://ieeexplore.ieee.org/document/7556087)
* [Analysis of linear predictive coefficients for gunshot detection based on neural networks](https://ieeexplore.ieee.org/document/8001552)
* [Acoustical detection of gunshots](https://ieeexplore.ieee.org/document/7128993)
* [Comparison of feature performance in gunshot detection depending on noise degradation](https://ieeexplore.ieee.org/document/7937601)
* [Gunshot detection in audio streams from movies by means of dynamic programming and Bayesian networks](https://ieeexplore.ieee.org/document/4517536)
* [Detection of gunshots using microphone array mounted on a moving platform](https://ieeexplore.ieee.org/document/7370532)
* [A novel approach for the detection of gunshot events using sound source localization techniques](https://ieeexplore.ieee.org/document/6292065)
* [Gunshot location systems the transfer of the sniper detection technology from military to civilian applications](https://ieeexplore.ieee.org/document/6922061)
* [Audio forensics from gunshot for firearm identification](https://ieeexplore.ieee.org/document/6804081)
* [Scream and gunshot detection and localization for audio-surveillance systems](https://ieeexplore.ieee.org/document/4425280)
* [Evaluation of Gunshot Detection Algorithms](https://ieeexplore.ieee.org/document/5620932)
* [Smartphone-based mobile gunshot detection](https://ieeexplore.ieee.org/document/7917566)
* [Investigation of Acoustic Source Localization algorithm performances for Gunshot Localization on helicopters](https://ieeexplore.ieee.org/document/7496132)
* [Accurate gunshot detection in urban environments using blind deconvolution](https://ieeexplore.ieee.org/document/8289452)
* [Gunshot Classification and Localization System using Artificial Neural Network (ANN)](https://ieeexplore.ieee.org/document/8850937)
* [Comparison between general cross correlation and a template-matching scheme in the application of acoustic gunshot detection](https://ieeexplore.ieee.org/document/6757698)
* [Gunshot recognition using low level features in the time domain](https://ieeexplore.ieee.org/document/8376372)
* [MIKES gunshot detection system prototype](https://ieeexplore.ieee.org/document/6830673)
* Patent Application US 20220157139 A1 - SYSTEM AND METHOD FOR PROPERTY MONITORING
* Patent Application US 20220148397 A1 - APPARATUS, SYSTEM, AND METHOD FOR SECURITY COUNTERMEASURE SYSTEM
* Patent Application US 20220148393 A1 - EMERGENCY EVACUATION PROCESS
* Patent Application US 20220122391 A1 - SECURITY SURVEILLANCE AND ENTRY MANAGEMENT SYSTEM
* Patent Application US 20220122361 A1 - AUTOMATED SURVEILLANCE SYSTEM AND METHOD THEREFOR
# Selected Door locks with AI or Networking
Note: there are many different products that are locks that could work for this purpose. These are just a few of them. 
* [Gimkok 6-in-1 Keyless Front Door Lock](https://www.amazon.com/dp/B09BZ5YZ98?ref_=posts&th=1)
* [SMONET](https://www.amazon.com/SMONET-Fingerprint-Electronic-Keypad-Bluetooth-Monitoring/dp/B08HLH2ZHP?ref_=ast_sto_dp)
* [Best Smart Locks for 2022](https://www.cnet.com/home/security/best-smart-locks/)
* [The best smart locks for a keyless home](https://www.techhive.com/article/582900/best-smart-lock.html)
# Potential Directions of this Project
My efforts and focus will most likely be towards one of two directions depending on which would be the most beneficial for my donation of time. I will either start creating an open-source API that would be a universal framework that supports a significant number of locking door mechanisms. Thus, creators of a safety system could plug-and-play various locking products. The other direction could be a open-source universal framework that would receive a API call and gave back an analysis of the sound that could support the task on the other end. I must survey the state of the art as it is now to determine what would be the most useful to the general public. 
# Special Considerations
Whatever system comes out of this project, it must be customizable. Tactics can change over time as more information becomes available. Responses must not be written in stone. Consider a few different situations and what would might possibly be the appropriate action:
* Gun fire outside of the school. Seems logical that every door in the school is shutdown.
* Gun fire inside a classroom. Seems logical that every door EXCEPT that classroom is locked. 
* Gun fire in a hallway with students changing classes. Possibly no lock down at all. 
* Fire alarm completely stops all lockdowns. 
However, these are just one person, without any law enforcement or military training, thoughts on what would be the appropriate action. Whatever system needs completely configurable. 

