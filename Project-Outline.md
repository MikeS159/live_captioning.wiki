# Project Aims
The aim of this project is to create a free (or very cheap) system for generating live captions for theatre plays, to expand inclusivity for deaf/hard of hearing patrons. Initially to be tested for one play in 2026?
If successful it could become a standard part of the Progress offering. As an open source project, other institutions would be free to use it.
# Limitations
Progress Theatre aims to be as inclusive as possible, but as a volunteer run theatre and registered charity, funds to achieve these aims are limited and money needs to be spent wisely.
# Current options
There are a few options commonly used for live productions to generate captions:
-	Stenographers, typing in real time, expensive due to the skill required
-	Re-speakers, repeat what they hear, using software trained on their voice to provide accurate text translation. Sometime accompanied by someone making small edits to obvious errors
-	Automatic speech recognition (ASR), software to analyse speech and generate captions. Least accurate method, especially if done live.
ASR is the only viable method from a cost perspective. The recent rise of open source AI transcription models makes this essential free, outside of any development effort, setup and purchase of equipment.
# Proposed method
Using a real time transcription model (or buffered offline model), generate chunks of text from audio captured via a microphone directed towards the stage (existing infrastructure?).
Initial testing shows that live generation has very poor accuracy, even for single speakers in a controlled environment. To improve this, the generated text will be used to determine (along with other factors) which part of the script has been reached. Displayed text will be pulled directly from the script. An approximate timing of the play may also prove useful as a factor for determining location.
Setup and deployment will look something like this, before performance:
-	Get digital version of the script, convert to a text file with important information only (character, line and any important sound effects)
-	Record a dress rehearsal so an approximate timing can be generated
-	Apply times to the generated text script
-	Connect PC running the software to AV. Audio input and video output (to screen displaying subtitled)
-	Run software
# Research

Initial research into this project is from these source

[Comparative analysis between a respeaking captioning system and a captioning system without human intervention](https://link.springer.com/article/10.1007/s10209-022-00926-3#Sec6)

[Offcom - The quality of live subtitling](https://www.ofcom.org.uk/tv-radio-and-on-demand/accessibility/subtitling)

# Subtitle presentation
There are 2 options for displaying subtitles, scrolling or block. Scrolling appears in time with the words as they are spoken, which minimizes latency. Block presentation shows blocks of text, before switching to the next block, often one sentence at a time or other sensible break point.
While block subtitles tend to have higher latency, they are generally considered easier to read, and allows more time to be spend looking at the scene rather than the subtitles.
As an example, look at a Youtube with uploader generated subtitles, which are shown in blocks. Switch to auto-generated which scrolls.
[What If It Rains Bananas For A Day?](https://www.youtube.com/watch?v=tRXy-b6_lBc)
# Accuracy VS Speed

# Potential Impacts

## On deaf audience members
## On other audience members
## On cast
## On support team

































