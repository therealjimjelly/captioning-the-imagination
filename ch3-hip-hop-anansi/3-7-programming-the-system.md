# 3.7 — Programming the System

Creating the captions for Hip Hop Anansi required the building and designing not only of the typefaces themselves, but also of the systems used to store, display and update them. There are no tools available that can do the type of creative captioning I was attempting straight out of the box, so it was necessary to build workflows (and even software) from scratch that would afford both the flexibility within the design and in process. As the rehearsal process was relatively short, I needed to build the system in such a way that I could make changes easily late in the game as things like blocking or ad-libs were likely to change all the way almost up to opening. I needed systems that could enable me to work smarter, not harder -saving me time on data entry in favor of more creative work. This would allow me to delegate work to others, and minimize the amount of re-making I would need to do should I change my mind on any of the choices that I made.

## The Scanner App

The production office at TDPS has Undergraduate and Graduate students that prepare typed-up scripts of each show for Stage management to use to create their calling books, instead of using the scanned versions. In past captioning experience, I relied on copying and pasting lines from this document, but for this project I was personally as much interested in developing ways to make the process of captioning easier and more efficient for myself and others in the future. As such, (in what could be considered somewhat of a tangent to the main focus of my work on this production) I looked for ways to automate the process of getting from a physical script to a usable spreadsheet. In particular, I was interested in the way that Artificial Intelligence (AI) could be harnessed towards this aim.

Coming up short in my attempt to find a one-stop-shop platform or service that could take a scanned pdf and output a file I could use as a base for captioning, I eventually found myself (with the assistance of ChatGPT augmenting my minimal skills in coding python) developing my own custom cross-platform application to achieve this. This app had two main functions -the first of which was to parse a scanned pdf, and output plain digital text by using an open-source Optical Character Recognition (OCR) model to detect and extract characters. In order to do this accurately it was also necessary that first the code checked to see if the scanned document was a double page spread, which it did by looking for a black line roughly in the center of the page (representing the spine of the book) (FIGURE 61). Detecting this line enabled the software to split the pdf pages into individual pages and make sure that each physical page was read correctly in sequence. It also enabled the calculation of an angle of skew of the page (if it had not been placed at right angles on the scanner bed), which could then be compensated for (FIGURE 62) prior to running the OCR model, to improve the accuracy of the output.

<figure>
  <img src="../assets/imgs/fig-61.jpg" alt="Scanned double page spread with a detectable spine and a significant skew on the right hand page">
  <figcaption>Figure 61: Example of a scanned double page spread with a detectable spine, and a significant skew on the right hand page</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-62a.jpg" alt="The same pages after programmatically splitting, de-skewing and contrast adjustment, left page">
  <img src="../assets/imgs/fig-62b.jpg" alt="The same pages after programmatically splitting, de-skewing and contrast adjustment, right page">
  <figcaption>Figure 62: The same pages after programmatically splitting, de-skewing and contrast adjustment</figcaption>
</figure>

Secondly, after extracting the words as plain text, the app took this output and ran it through a custom Machine Learning model to try and detect character names and stage directions, and separate them from the lines themselves. I trained the AI on a small dataset that I put together of examples from the scripts of TDPS’ 2024/5 mainstage productions -Emma, Metamorphoses and Hip Hop Anansi -all of which had different, but still relatively standard, formatting styles. Metamorphoses, for example, used all-caps followed by a colon to dictate character name, with the dialogue appearing on the line below whereas Hip Hop Anansi used all-caps followed by a period and the dialogue continuing on the same line.

After classifying the text elements, the app was then programmed to output a spreadsheet (FIGURE 63), with names in one column, dialogue lines in the next, and stage direction deleted. The finished output was by no means perfectly accurate, but it was correct enough to stand as a usable first pass that needed minimal cleanup and demonstrated the potential to save hours, if not days of work. Where simply copying and pasting lines in previous processes had taken days of my time to complete, the same process using this application for Hip Hop Anansi took a single day -with 90 percent of that time spent on development of the app itself.
I felt uncomfortable with the inclusion of copyrighted material within the training data (even though any potential distribution of this app would not include the raw data, rather just the trained model, which would therefore not allow an end-user to access it), so I opted to paraphrase many lines, and ask ChatGPT to create a lot of invented examples using the same formats to use as the training data instead of the text that I had lifted from the real scripts, further obscuring the origin. The dataset (FIGURE 64) and resulting model were still very small -both in size, and narrowness of style, which makes the model in its current form hyper-specialized to these particular scripts and unlikely to be useful to the general public unless significantly expanded upon. This is an undertaking that I may take on at some point in the future.

<figure>
  <img src="../assets/imgs/fig-63.jpg" alt="Example output from the scanner app">
  <figcaption>Figure 63: An example of the output from the scanner app. Not perfect, but requiring minimal cleanup - and still quicker than typing!</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-64.jpg" alt="Selection of ChatGPT generated training data for the custom AI model">
  <figcaption>Figure 64: A selection of some of the ChatGPT generated training data for the custom AI model. It really wanted to use names of characters from history or well-known IP, rather than make some up.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-65a.jpg" alt="Screenshot of some of the code and the GUI for the scanner app, 1">
  <img src="../assets/imgs/fig-65b.jpg" alt="Screenshot of some of the code and the GUI for the scanner app, 2">
  <figcaption>Figure 65: Screenshot of some of the code and the GUI for the scanner app.</figcaption>
</figure>

## Spreadsheets and Isadora

To manage the storing, display and appearance of the captions, I decided to adapt an approach I have used for previous creative captioning projects that I have worked on -where a single spreadsheet contains all the information needed as pure text (FIGURE 66). This spreadsheet would have a column for the character name, a column for the line style, and a column for the line itself. Each row would represent a new caption.

<figure>
  <img src="../assets/imgs/fig-66.jpg" alt="Version 1 of the Excel spreadsheet">
  <figcaption>Figure 66: Version 1 of the Excel Spreadsheet</figcaption>
</figure>

Isadora does not natively support spreadsheet files, be that Excel or Numbers -so instead I exported the captions as a tab-separated-values (.tsv) format (FIGURE 67), which uses nothing but plain text, with tab characters delineating each column, and returns / new lines separating the rows. Software like Isadora can parse these files as an array of data, with the ability to step through rows in the file and send the value within each column to a different output. Using this system, it is possible to programmatically send the content in the “Line” column for each row to the text input, and use the data in the “Character” and “Style” columns as switches, to turn on and off various effects, or apply the correct typeface for that character. This spreadsheet also had a column for surface, which accepted a numerical value and routed the caption to the corresponding caption bubble. This meant that I could build globally applicable effects, typeface styles and surface mappings, and edit lines to assign or re-assign those properties by simply changing a value in one column of the spreadsheet. 

This workflow saved hours - perhaps even days - of time that would have been spent rendering individual lines as image or video files, and meant that changes could be made easily all the way through tech. It also required significantly fewer assets to manage. In the end, there were almost 900 individual lines of dialogue which, should they have been image or video files, would have been incredibly difficult to keep track of, and would have taken significant time and effort to sort through to find and replace as and when updates and edits were needed. It also meant that only one file needed to be swapped out for our understudy performance, where some references to the gender of one character (played by a female-identifying overstudy and male-identifying understudy) in in the script meant that we needed a different caption file depending on which actor was performing.

<figure>
  <img src="../assets/imgs/fig-67.jpg" alt="The resulting .tsv file">
  <figcaption>Figure 67: The resulting .tsv file</figcaption>
</figure>

Another significant benefit of this approach is that the code for the captions could be completely self-contained. Running the logic for the caption display in its own permanently-running “background scene” meant that captions could go forward and back, jump, reset etc. independently of the other cues, so if actors skipped lines, or were particularly quick or slow in certain sections we didn’t have to fire other cues until they were actually supposed to happen.

The other main reason I used this approach is that it enabled me to delegate tasks in the most productive way possible. By networking a second computer to the main show computer and sharing the spreadsheet file on that network, it was possible for Lee Talbot, my assistant, to be editing captions for accuracy, re-assigning surfaces as blocking changed, and line-breaking the captions where needed at the same time as I was working on programming other elements, or during runs where the operator had control of the computer. I programmed the patch to re-import the .tsv file every time the showfile opened, we moved to a new caption, or upon the press of the “r” key on the keyboard (which I had set as a reset button) so that updates appeared almost live.

While .tsv is a useful file format for ingesting into Isadora, and while it is plain text so is readable and relatively easy to make small edits in any basic text editor software, it is not particularly intuitive to make consistent large, or bulk edits (like reassigning tens of captions in sequence to a different surface), so I wanted to still be able to use Microsoft Excel to be able to do this. The fill handle and ability to select multiple rows at once would make bulk editing much faster, and being able to tab down within columns using arrow keys, not having to use the mouse, was essential in keeping up with making edits during dress runs of the show -which was the best time to ensure our accuracy and positioning. It would have been inconvenient to have to take notes on every edit needed and implement them after the run -if not impossible -as it would take more time to write a note that would make sense later than edit a single value there and then.

Additionally, Excel afforded me the ability to implement a number of custom macros (small, automatic pieces of code) that could speed up common tasks that came up when editing the spreadsheet. One of these common tasks was splitting lines into two separate captions. By default, the way to do this would be a multi-step process of selecting the latter half of the line and cutting and pasting it into a newly inserted line and then copying the information from the other columns across. With the assistance of ChatGPT, I was able to develop a macro that enabled an editor to simply type a “\” character at the point they wanted a line to split, and it would programmatically complete all the steps to do that in under a second. Likewise, I built a function to merge a caption back up into the line prior by typing a “<” at the start of the line.
Unfortunately getting Excel to cleanly edit and save TSV files proved more challenging than I had hoped, due to a bug I discovered in the way it formatted UTF-8 encoded text (which is the format Isadora needs to read). Eventually, the solution for this issue was a complex series of scripts that were triggered whenever save was pressed. Firstly, the captions were edited in a macro-enabled excel file (.xlsm) rather than a TSV. When saved, this file automatically saved a second copy of itself without macros enabled (.xlsx), which a python script that I had set to run continuously in the background recognized a change in, and converted to a TSV file of the same name. The entire process took around 2 seconds to complete every time, and that meant we were still able to have our near-live updates to the captions upon edits in the spreadsheet, while still providing us with the macros I had built and native excel tools that could speed up, and make the editing process easier.

Using a bespoke system like this also enabled us to expand what we could do if we realized we wanted new functionality at some point. For example, midway during tech, we discovered that it would be really useful to be able to edit the text size of each line, so I added a new column with a size multiplier. As we had already scaled the default font size for each character and tuned them individually to the surfaces, I was loath to undo all this work halfway through tech by resorting to direct control of the font size from the spreadsheet instead. A multiply factor that assumed a value of 1 (i.e. no change) if no value was entered in the column meant that we could focus on only adjusting lines that felt particularly small, or we wanted to make them bigger for emphasis. One place we used this to particular effect was during repeated lines, where the caption slightly increased in size on each repeat -which served double duty of providing a visual cue to d/Deaf audience members that a line had been repeated -and helped communicate the increasing emphasis on each time it was said.

Another feature that I added during tech was the ability to control line breaks within a single caption. By default, Isadora worked out how to wrap the text by itself based on the aspect ratio of the surface, but this sometimes resulted in words being awkwardly stranded in their own lines, or lines that were just slightly too long and looked unbalanced against the rest of the caption. To address this, I programmed in some logic that told Isadora to replace a “|” character with the regex symbol “\n\r”, which computers parse as an instruction to move to a new line (and hide the symbol from view). This enabled us to augment Isadora’s text wrapping algorithm by overriding it through quick and efficient insertion of a single text character, with the results pushed back to the captions themselves just like everything else in the caption spreadsheet.

Lastly, I realized that there were multiple times I needed all the kids to speak at once. While I had built logic to do this, it was not as customizable as it turns out that I needed. When it detected the character name “KIDS” in the name column, my original version of this programming simultaneously displayed the same line in each one of the kids’ typefaces -but to default surfaces based on where the kids “home bases” were on the set. However, as rehearsals went on it became obvious that the kids were not always going to be in those same places, and I needed a way of specifying which surface each kids’ captions should go to. Solving this took a bit more brainpower than expected, but I eventually came up with a solution that, while not elegant, did work. Previously, when Isadora received a KIDS caption, it completely ignored the surface number as it was already sending out to a predefined set of them. Now for these captions, I could write in a value like “12345” and it would route these to the children’s typefaces in the order ‘Spray, Gab, Two-Turn, Ai-ght, Worm’. In this example Spray’s caption goes on surface 1, Gab’s on 2, etc. If I wanted Spray’s to be on surface 6 instead, but the others to stay the same, that value would be “62345” instead.
While having this functionality meant we could make essential changes to the physical layout of the captions, allowing them to be in proximity to their characters wherever they were on stage, it did slow us down significantly as we had to be able to remember which order of children the program would map the surfaces in. I wrote a cheat-sheet (FIGURE 68) with the surface labels numbered, and the order of the children, which helped mitigate this.

<figure>
  <img src="../assets/imgs/fig-68.jpg" alt="Cheat sheet for remembering surface numbering and the order of the characters">
  <figcaption>Figure 68: Cheat sheet for remembering surface numbering and the order of the characters in sections where the kids speak simultaneously</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-69.jpg" alt="Design Notes page of the Media Bible">
  <figcaption>Figure 69: Design Notes page of the Media Bible, where Talbot and I could keep track of upcoming tasks.</figcaption>
</figure>

## Effects

In addition to the typefaces themselves and the use of multiple surfaces across the set, an important feature of the captions I wanted to implement was the ability to add effects that could help communicate tone. While the fonts were able to give an idea of each character’s personalities, it wasn’t able to highlight how the performance of that dialogue could change line-to-line. Using punctuation and capitalization was able to get me some of the way, but I still felt there was something missing.

Concerned that I might be setting myself an open-ended challenge (I didn’t want to find myself in a place where I was building bespoke effects on a per-line basis) I set out to instead create a palette of effects that I could draw from and even combine if wanted. These effects would be controlled from the spreadsheet much like size and surface, by typing the assigned keyword/s into the effect column. On the Isadora end, I was concerned about the processor impact that having all these effects could create. In order to make these effects cumulative so several could occur at once, I wouldn’t be able to simply switch which effect the text was being routed through. Instead, I had to chain them together (FIGURE 70) into one singular route and build logic to switch off any that were not in use. Turning an effect down to zero intensity could still create phantom processor drain, so being able to fully bypass and disable unused effects was vital. In order to create these effects in an acceptably performant manner, I found myself usually relying on 3rd party code instead of Isadora’s built in tools. Many of the effects. For example, a VHS-style glitch effect (which ultimately was cut, but was originally used for Two-Turns’ sampled lines) would have required the use of several effects in Isadora combined together. Others had single-node options, but were significantly less performant than third-party alternatives. For these third-party effects, I utilized open-source code from a website called shadertoy.com, which is a repository of video shaders (effects and fully live-generated visuals) written in GLSL code (FIGURE 71), which runs incredibly fast on Mac Graphics Processing Units, and made sure that the rest of the show did not slow down, or start stuttering.

<figure>
  <img src="../assets/imgs/fig-70.jpg" alt="The effect chain in Isadora">
  <figcaption>Figure 70: The effect chain in Isadora.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-71.jpg" alt="GLSL code from Shadertoy.com in use for the wiggle effect">
  <figcaption>Figure 71: GLSL code from Shadertoy.com in use for the "wiggle" effect.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-72.jpg" alt="Production photo demonstrating the wiggle effect as Anansi laughs">
  <figcaption>Figure 72: Production photo by Emily Pan, demonstrating the "wiggle" effect as Anansi laughs.</figcaption>
</figure>

## The Operator Experience

As much as the design and accuracy of the captions was important to the success of this production, I was well aware from previous creative captioning experience that the outcome also depended on the environment and systems I set up for the operator. Isadora has a the benefit of having minimal native control layouts, and instead encourages the creation of quite complex custom views with buttons and text readouts and previews to enable the designer to specify the exact way they want the operator to control the show -or to build in bespoke functionality that they know would be of use to the operator. I knew, for example, that the operator would need to be able to see the current line and the line that was up next in order to know when to advance. Likewise, I knew that my operator would need to be able to skip forward and backwards in case of prematurely firing the next caption. I built this functionality, connected to a keyboard button for each (“a” for forward, “b” for back -although this exact key mapping was intended as a placeholder, as later I was able to ask my operator which keys they wanted to use for each function, and remapped them accordingly).

I was also aware that it was likely that we would need the ability to jump to specific lines without having to fire through every single caption in sequence to get there, and I built this functionality on the second day of tech, which helped speed up our ability to reset and be ready to run scenes out of order as necessary in rehearsal.

Towards the end of tech, I realized that we also needed the ability to cue up a caption of potentially unknown line number “in blind” -i.e. without skipping through them in a way that is visible to the audience. To achieve this, I adapted the “jump” function with the addition of plus and minus buttons that increased or decreased the line number (from the current caption index) in the jump field, ready to be fired (FIGURE 73). Without features like these for the caption operator, it is possible for the captions to get out of sync with the performers should lines be skipped -and from previous experience, I know that it can be quite difficult to orient oneself to get back in sync. They also ensure that this re-syncing process is hidden from the audience, which is vital to the professional appearance of the production, and for maintaining the trust of the patrons watching who rely on the captions to be accurate.

<figure>
  <img src="../assets/imgs/fig-73.jpg" alt="Screenshot of the operator view">
  <figcaption>Figure 73: Screenshot of the operator view</figcaption>
</figure>

The User Interface for the operation of the captions themselves was only one element in my attempt to create an intuitive experience for the operator. Equally as important was the ability for them to successfully power on, run checks on, and, if needs be, troubleshoot the system. If the projectors cannot be ascertained to be working correctly, it cannot be guaranteed that the captions and other content that are of particular importance for d/Deaf audience members will be correct either.

Towards this aim, I utilized a technique I had developed over the last few shows at UMD, by using a built-in Mac application called “Automator” (FIGURE 74), which allowed me to create a single button on the desktop of the computer that would in sequence open the applications needed to control the projectors, power them all on, and open the correct Isadora file. Once the Isadora file had opened, the projectors displayed a mapping grid, and text saying “[CAPTION]” into the center of every surface, for the operator to be able to quickly visually ascertain that the mapping and routing were correct, and that no projectors were offline, or had been knocked from their correct focus. This view also enabled the operator to get feedback that the audio feed needed for the reactive effects was live and being ingested correctly by the computer. Once the operator was happy that everything looked correct, they had a single, simple button to press entitled “Looks good! Start the show!” which moved the video into the preshow cue, and reset the captions to the first line.

<figure>
  <img src="../assets/imgs/fig-74.jpg" alt="Screenshot of the Automator sequence">
  <figcaption>Figure 74: Screenshot of the Automator sequence.</figcaption>
</figure>

We discovered a frustrating bug during tech where one of the projectors would habitually fail to display any output upon powering on, with the only solve we could find being switching it to another resolution and back to the required 1920 x 1200 pixels, requiring my operator to a) identify the problem and b) go into the system settings of the computer to fix. As this was consistently happening every day, I was concerned about adding this additional labor onto the plate of my operator, so I began searching for a seamless solution to solve it. Eventually, I came across an open-source command-line application called DisplayPlacer*, which enabled me to save and recall a display configuration, and could be automatically run as part of my Automator package. Using DisplayPlacer, I was able to get the computer to automatically switch the troubled projector from its default resolution, to a different one and back instantaneously and without the need for any input from my operator, which gave me as a designer much more confidence that this step would not be missed or not completed fully, resulting in the captions appearing incorrectly, which would have had a significant negative impact on the audience experience.

From previous experience operating captions for shows, I knew that my operator would have very limited capacity to take cues in addition to following the dialogue, as it would have required them to split their focus. As such, I decided quite early on that I would have all video cues that weren't captions triggered via show control, so that my operator did not have to think about them at all. Between myself, the stage manager and the sound designer, we decided that this show control should be fired from the QLab, rather than from lighting. There were two main thoughts behind this reasoning, the first of which being that most cues were tied temporarily or thematically to sound cues anyway -I had a video cue planned almost every time there was a sound effect. Secondly, that using QLab 5’s collaboration mode, my assistant and I would be able to remotely edit the QLab file and insert the OSC cues that we needed without having to wait until the lighting desk was free, or have someone else program them for us -and saved a massive amount of additional back-and-forth communication to work out placement, when we could instead look ourselves to see what each cue did and when it went. Using OSC in this way meant it was vital to keep track of not just my own cue numbers, but also those of the sound cues that we were tacking on to, so I added an additional column to the cue list to note these.

<figure>
  <img src="../assets/imgs/fig-75.jpg" alt="The operator's physical view">
  <figcaption>Figure 75: The operator's physical view.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-76.jpg" alt="Cue List page of the Media Bible">
  <figcaption>Figure 76: Cue List page of the Media Bible, to track cue numbers and what sound cue number they should be triggered by.</figcaption>
</figure>
