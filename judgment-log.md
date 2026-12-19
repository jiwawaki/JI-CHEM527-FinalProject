# Judgment log: Judah Iwawaki

## How I used AI in this project

The assistant was used as a tool for two main jobs, high-level questions to gain understanding and 'large' coding jobs I do not have the expertise to carry out. First, ClaudeCode was used as a soundboard for ideas when drawing up the outline for the whole project, as well as the plan to carry out each section. For example, when preparing the visual summary, I pitched my ideas for 3 figures that I thought would represent the whole project well but asked the assistant to look for gaps or chaff in my ideas that could make the visual summary unclear. I often asked the assistant to reply to me with clarifying questions containing multiple choice answers, like we practiced in class. Additionally, I'd ask for explanations or expectations of output for code cells I could not read. I intentionally left some of these that the assistant provided as artifacts in the FinalNotebook, seen as "*Scientific choice:*" (an explanation) or "*Expected output:*" (an expectation). These practices ensured it was my ideas being carried out with AI support, not the other way around. The visual summary is also a good example of the second major tool AI was used for. The visual summary code cell is one I am vastly unprepared to write. After planning the output I wanted from such a cell, I would ask the assistant to provide the cell for me, then examine the output for accurate execution. While simple, it was common. Much of the code in the notebook was copied, pasted, and scrutinized to mirror the way much of the code we used in the course was written for us.

## Entries

###  Dec 7

- **What the assistant suggested:** 
I had the assistant calculate the position of the 2.77 ppm column of interest, as well as its neighbors, using the bin increment and starting ppm value, then, print them so I could check. 
(Also, it surprised me: the assistant  noted I had the notebook in the wrong folder, a folder the git would ignore! I didn't know it was tracking file location as well.)
- **What I did:** 
The printed columns were incorrect, they were 5 bins off, catching the columns surrounding 2.87 ppm rather than 2.77. 
(I moved topic.ipynb to the correct position and verified it would be pushed with the "git..." instructions of task 3.)
- **Why, from my data:**
The columns I'd asked the assistant to call, positions 411-416, did not account for the 5 bins removed from the dataframe (see proposal.md) so I adjusted the positions to 406-411 and reran. Then, 2.77 ppm and its neighbors were displayed as desired.
(I need the git to catch this file when I push it to the repository for submission! The series of instructions in task 3 did include a verification that it would be included in the push.)


###  Dec 15

- **What the assistant suggested:** 
Instead of creating a table in Section 0: Context containing a single replicate column, which I tried to optimize for simplicity, the data should be classified with separate columns for repeated spectra and repeated sample preparations.
- **What I did:** 
I approached the literature and compared it to AI reasoning, then verified it's expected output.
- **Why, from my data:**
Crossreferencing the orignal paper with the n value proposed if all repetitions are included as individual data points, n = 449, versus the n = 364 rows used in the paper, only recognizing reprepared samples and not rerun spectra on the same sample, the n = 364 value is the accurate representation of the number of samples to be analyzed in the notebook so I deemed two replicate columns necessary for context.
(Is grounding my check in literature values rather than personal notebook values acceptable?)


### Dec 18

- **What the assistant suggested:** 
The assistant calculated the bisallylic ratio of the standard reference spectra in Section 1. Processing using 41 pure olive oil standards. It then used that ratio in calculating standard deviation / noise.
- **What I did:** 
I did two checks by hand to verify this calibration before progressing to Section 2. Integration.
- **Why, from my data:**
The first check was to print the window used for the bisallylic and methylene proton peaks. These came out centered on 2.77 ppm and 0.91 ppm respectively as expected (see Section 0. or proposal.md). The second check calculated one of the ratios by hand without the function the assistant created for each of the 41 standards. This calculation matched one of the STD runs to the sixth decimal place 0.057792 and 0.57792.


### Dec 18

- **What the assistant suggested:** 
The pivotal one-band calibration reported fitted slopes and r^2 values. These were 0.537x and 0.965 for the conventional sunflower oil in an extra virgin olive oil blend, one of the two blends selected for Fig 3's example.
- **What I did:** 
As an example of a visual check, Fig 3. has easy-to-read axes and it should be clear upon calculation if these are correct.
- **Why, from my data:**
A simple, mental rise-over-run calculation shows the slope of each curve to be ~0.5x (An increase of 10% linoleic fraction (y) as VO % (x) increased from 0-20%). Additionally, the data hug the line of best fit in a pattern recognizable as r2 >> 0.9



