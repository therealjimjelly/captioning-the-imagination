# 3.5 — Typeface Design

As discussed in the research section of this chapter, I wanted each character to have a visually distinct typographic identity that could draw from recognizable eras and facets of Hip-Hop. While many of the design choices came from the research and my dramaturgical analysis of the text, I also took great inspiration from the renderings of the costume designer, Emil Mendoza. These renderings were invaluable to me for my own development of the typefaces and for demonstrating and communicating my choices to the director. The ability to juxtapose type next to an image of the character served both to inspire new ideas and directions and as a sort of immediate litmus test that could show me very quickly if it “felt right” or not.
I needed to ensure that the type treatments I designed were actually re-creatable in the projection software I was going to use. So, before I got too far into the weeds drawing up concepts, I had to decide what software that would be, and design in there from the start. I decided to use Isadora for this work as I already had significant experience using it for captioning and I knew it allowed me the customizability and flexibility that would lend itself well to this task. Something that my coursemate Leo Grierson also noted was that Isadora (especially the visually disorganized way in which I program with it) has a tendency to resemble a spider’s web through its knot of connecting lines (FIGURE 20). This little dramaturgical connection, while being entirely invisible to the audience, and having absolutely zero effect on the actual content of the design, was nonetheless a fun Easter egg for me.

<figure>
  <img src="../assets/imgs/fig-20.jpg" alt="Screenshot of the Isadora patch with overlapping red connection lines forming a web effect">
  <figcaption>Figure 20: A screenshot of the Isadora patch, with overlapping red connection lines forming a web effect</figcaption>
</figure>

## Spray

Spray, as their name suggests, is the graffiti artist of the group – and despite this providing the most explicit jumping off point for typographic inspiration, I ended up going through several iterations when developing their typeface. In my original version (FIGURE 21) that I presented to Hernandez, I used a handstyle font, placed over a spray paint texture background. These captions were intended to stack, so that with every line the spray texture animated over the top of the previous line, erasing it. I eventually found this use of a background element to be both visually distracting and annoying to program. The original thinking behind this choice had been that it would serve to differentiate from Two-Turn who also had a graffiti-inspired type. However, scaling the background to match the length and size of the caption and to work on surfaces of significantly varying aspect ratio proved to be a challenge -and one that did not eventually feel worth it. Instead, I opted to look for typefaces that incorporated drips to keep the artsy, messy style that the previous idea had been scratching at.

<figure>
  <img src="../assets/imgs/fig-21.jpg" alt="Initial concept plate for Spray's typeface">
  <figcaption>Figure 21: Initial concept plate for Spray's typeface, showing typographic inspiration, Mendoza's costume research and rendering, and a first draft of the caption style.</figcaption>
</figure>

Unfortunately, I struggled to find anything that was legible enough for my liking -too many had distorted letter forms that I knew would raise access issues. Many of the fonts were also quite angular and/or in all-caps, which felt too brash and aggressive for Spray’s character. Annoyingly, some of the better typefaces were missing glyphs like exclamation points and speech marks, which made them effectively useless as these are necessary for helping to parse tone. Through the tech process, I tried out several typeface options -many of which Hernandez ended up quite liking. She was ultimately willing to trust me when I came back and said I still thought it was not right, and it became a bit of a running joke that I would have a new font every day.

Eventually, after having sunk more hours than I had intended to in search of the perfect preexisting font, I gave up on trying to find one, and instead decided to make my own. Redownloading an app called iFontMaker I had used to create fonts for the very same reason on the show Sirens six years prior, I drew out a simple typeface (FIGURE 22) within about 20 minutes. To get the lines to feel like graffiti, and to help myself work out where to raise the pen, I found myself drawing each one pretending I was spray painting, making “pssshhht” noises as I went, much to the amusement of my assistant. After drawing the letter forms, I went back and drew on details of drips and thicker sections at the start of each drawn line, to mirror the more intense burst an aerosol makes when you first press the button. Trying out this font was a bittersweet experience. Sweet, as I realized it was exactly what I had been looking for the whole time (recognizably graffiti, but still legible and friendly with all the glyphs I needed) but bitter, as I realized how much time I had wasted looking for something when I could have made it myself from the beginning. Thankfully, Hernandez also liked this new font better than the previous ones. The finishing touch to Spray’s typeface was an animated drip effect (in addition to the static drips drawn into the font itself). To create this, I used a video of ink running down a wall as a displacement map (a technique where one video is used as a template to warp and distort a second video).

<figure>
  <img src="../assets/imgs/fig-22.jpg" alt="Screenshot of the process drawing Spray's custom typeface in iFontmaker">
  <figcaption>Figure 22: Screenshot of the process drawing spray's custom typeface in iFontmaker.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-23.jpg" alt="Screenshot of Spray's Isadora Patch">
  <figcaption>Figure 23: Screenshot of Spray's Isadora Patch</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-24.jpg" alt="Spray's finished typeface">
  <figcaption>Figure 24: Spray's finished typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-25.jpg" alt="Spray's finished typeface in a production photo">
  <figcaption>Figure 25: Spray's finished typeface in a production photo by Taneen Momeni.</figcaption>
</figure>

## Two-Turn

Two-Turn is the character connected most with nostalgia in the show -he obsesses over his records of Hip-Hop tracks, and was given a 90s-inspired costume design heavily inspired by looks from shows like Fresh Prince of Bel Air that used strong bold colors and geometric shapes. I wanted a caption style for Two-Turn to immediately invoke that era, so in my initial design, I used a lightly wildstyle-inspired graffiti font named ROADVANDERS and adapted it to include a gradient that slowly morphed color (FIGURE 26). This font came in two versions -one just featuring a shadow / extrusion effect, and another to act as the fill, or front face of the text, which could be layered upon each other to create a classic 3Dstyle graffiti look. Creating the color morph effect required some out-of-the box thinking, as Isadora does not natively have a way to use a gradient as a fill for a text item. To counter this, I used a technique that I would then reuse in other typefaces -using the text as a “mask”. This effectively turns the text into a stencil to reveal an image (in this case a gradient) in the layer below, which would take the shape of those letters. As I wanted the gradient to only go vertically across single lines, rather than cover the entire caption, I had to write some code to analyze the text and recognize how many lines it was being rendered as and duplicate and scale the underlying gradient such that it sat correctly, lined up underneath each line of text.

<figure>
  <img src="../assets/imgs/fig-26.jpg" alt="Initial concept plate for Two-Turn's typeface">
  <figcaption>Figure 26: Initial concept plate for Two-Turn's typeface, showing typographic inspiration, Mendoza's costume research and rendering, and a first draft of the caption style</figcaption>
</figure>

Ultimately, however, when viewed on the surfaces themselves, it became obvious that audiences would struggle with reading this caption style -especially during a section where it appears on the curve of the turntable. It was simply too detailed to be legible from both a distance and at lower resolutions. Likewise, the gradient created an inconsistency in contrast across the caption line -with the top half of the characters often being much harder to pick out from the background of the caption panel. I additionally found that the changing hue of the gradient created a temporal inconsistency with contrast. Where a caption might have been easy enough to read one moment on one surface, on another it may have been significantly less so. Any audience members who looked at the caption at this inopportune time were likely to have a significantly worse experience of it.

Fixing this issue took multiple attempts. Firstly, I searched for a new font with more standard letter-forms, but was still available with a shadow version that I was able to stack together to create the desired 3D effect, eventually stumbling across one called Rhuma Sinera. Secondly, after first just trying to pause the gradient color change effect, I opted to remove it entirely and instead utilized a solid orange interior. In an attempt to increase contrast I also added a white outline to the text which had the effect of also making it feel a bit more like the retro graffiti that I had taken inspiration from. In both this typeface and the original one, the default vertical line spacing was bigger than the typefaces for any of the other characters. This caused an issue where Two-Turn’s lines took up significantly more vertical space, and meant I had to set it to a smaller font size to make sure the same number of lines fit within the caption surfaces. This was necessary as, while Isadora can increase line spacing, it cannot make line spacing any smaller than the font’s default. As the smaller size created unacceptable legibility issues, I found a script that enabled me to manually adjust the line-spacing baked into the font file itself in order to solve this.

At the time, I believed these adjustments were enough to enhance readability without compromising aesthetic. However, at Faculty Run I received notes that Two-Turn’s lines had been significantly harder to parse than the other characters’. Sitting at the back of the theater and looking at it again with fresh eyes, I realized that my outline alongside the narrow tracking (how close the letters are to each other laterally) was causing the font to be seen at a distance as a mash of thin white vertical lines. I surmised that increasing the tracking would have solved this issue, but unfortunately this is not a feature Isadora offers. I attempted to find a similar script to the one that had been able to solve my line-spacing problem, but I was unable -and had to think of another solution. Initially, I was loath to remove the outlines as I thought they were very important in making it feel like the sort of graffiti I was referencing, but after experimenting with it for a while, I realized that it reading as graffiti was much less important to this character than it simply feeling retro. Still sticking with the same font, I removed the outlines and changed my color pairing to a more vivid purple for the shadow/extrusion, and a bright yellow for the text fill (FIGURE 27).

<figure>
  <img src="../assets/imgs/fig-27.jpg" alt="Two-Turn's final font treatment">
  <figcaption>Figure 27: Two-Turn's final font treatment</figcaption>
</figure>

Another particular challenge for Two-Turn’s captions is that at one point, he speaks through a sampled recording that he plays off his DJ Deck, which the actor mouths. I wanted to be able to clearly indicate that those lines are being spoken by Two-Turn using the recordings as a proxy for his own voice. The large circular structure on stage that Two-Turn hung out in had already been successfully set up (through the use of the LED tape activating and spinning around it to the music) as a sort of giant inverted turntable, so I thought that projecting onto it in Two-Turns font for those lines (and only those lines) would be able to communicate this idea. (FIGURE 28-30) Mapping this text to a curve proved slightly complex, as Isadora cannot natively make text follow a path, so I instead ensured that the text fitted neatly on a single straight line and warped it to follow the circle. (FIGURE 30)

<figure>
  <img src="../assets/imgs/fig-28.jpg" alt="Production photo of Two-Turn's penultimate caption style">
  <figcaption>Figure 28: Production photo by Taneen Momeni from final dress, of Two-Turn's penultimate caption style.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-29.jpg" alt="Production photo of Two-Turn's penultimate caption style using the turntable set piece">
  <figcaption>Figure 29: Production photo from final dress, of Two-Turn's penultimate caption style, using the "turntable" set piece as a surface. Photo by Emily Pan.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-30.jpg" alt="Mapping the Turntable Curve in Isadora">
  <figcaption>Figure 30: Mapping the Turntable Curve in Isadora.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-31.jpg" alt="Two-Turn's Isadora patch">
  <figcaption>Figure 31: Two-Turn's Isadora patch.</figcaption>
</figure>

## Anansi

For Anansi’s font, I was inspired by the bejeweled typefaces of the Southern Rap subgenre (FIGURE 32) -pioneered by design companies like Pen and Pixel. Shawn Braush, one of the founders of that studio describes the invention of their aesthetic as being a defiance to more overtly violent and political artwork that was the prevailing aesthetic at the time. (VICE JAPAN, 2015) Instead, this style served as a gaudy, and often comical, expression of their clients’ desires of capitalist excess. Anansi, hell bent on hustling his way to the win of the Fly Pie, felt like the perfect match for a reference to this era of Hip-Hop. His interactions with the audience as he reacts to overhearing his children plotting against him to steal the pie for themselves, and his own scheming and evil laughter set him up as an over-the-top, almost pantomime character. His material ambition matched with his gaudy performance seemed to connect well with the visual language of this sub-genre.

<figure>
  <img src="../assets/imgs/fig-32.jpg" alt="Initial concept plate for Anansi's typeface">
  <figcaption>Figure 32: Initial concept plate for Anansi's typeface, showing typographic inspiration, Mendoza's costume research and rendering, and a first draft of the caption style.</figcaption>
</figure>

To create Anansi’s typeface, I once again utilized the technique of using text as a mask for an underlying image texture -this time an array of diamonds. In the original demo of this text treatment, I had a relatively blocky font with a moving glint effect on the diamonds in the text to try and push this ostentatious appearance. Later on, in tech, I realized that the movement was likely to be too distracting.

Similarly, the use of the heavier, squarer typeface made the texture take up more surface area relative to the outline. This pushed the visual balance away from the shape of the letters themselves and instead made the detail in the texture more prominent, which hampered readability. Attempting to solve this, I opted for a thinner, serifed font with more space around the characters and lowered the contrast of the texture to try to make it carry less visual weight.

<figure>
  <img src="../assets/imgs/fig-33.jpg" alt="Anansi's final type treatment">
  <figcaption>Figure 33: Anansi's Final Type Treatment.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-34.jpg" alt="Isadora patch for Anansi's caption style">
  <figcaption>Figure 34: Isadora patch for Anansi's caption style.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-35.jpg" alt="Production photo showing Anansi's captions">
  <figcaption>Figure 35: Production photo by Taneen Momeni showing Anansi's captions</figcaption>
</figure>

## Worm

Worm’s typeface was inspired by the artwork from early Tribe Called Quest albums (FIGURE 37). Worm’s character, the dancer of the group, seemed to lend itself to the easy, more organic handwritten shapes. I liked the idea that Worm’s font could always be doing the worm, so I wanted to find a way to integrate this movement in a way that would not feel too distracting or affect the ease of parsing its text. I duplicated the typeface, stacking a bright green version on top of a red version, offsetting them slightly, and gave just the top green layer a very slight wiggle effect. This wiggle effect would later be reused much more prominently for emphasizing lines for other characters, but I kept it almost imperceptibly subtle here, with a low frequency and amplitude so that it moved slowly, and only a short distance. I found the effect of this movement particularly successful, as it gave the caption a sense of life within the text itself, without feeling like an effect laid over the top.

<figure>
  <img src="../assets/imgs/fig-36.jpg" alt="Concept plate for Worm's typeface">
  <figcaption>Figure 36: Concept plate for Worm's typeface, showing typographic inspiration, Mendoza's costume research and rendering</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-37.jpg" alt="Isadora patch for Worm's typeface">
  <figcaption>Figure 37: Isadora patch for Worm's typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-38.jpg" alt="Worm's final typeface">
  <figcaption>Figure 38: Worm's final typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-39.jpg" alt="Production photo showing Worm's final typeface">
  <figcaption>Figure 39: Production photo by Taneen Momeni showing Worm's final typeface.</figcaption>
</figure>

## Ai-ght

Ai-ght’s font took inspiration from album artworks from Tyler the Creator (FIGURE 40) and other visual references like the opening titles of the Comedy Central show Broad City (FIGURE 41), and from DJ Kool Herc’s Back-to-School jam invite. Ai-ght’s character is the hype-woman (or hype-man, in the case of our understudy) of the group, so I wanted to find something fun, colorful and bold. Mendoza’s costume design felt cool, but with a childlike playfulness, which led me to a cartoon / hand-drawn style. Creating the look meant stacking a few versions of the font on top of each other (FIGURE 42), like I had for Two-Turn. To give it some life and energy, I randomly wiggled each layer independently of each other by a couple of pixels in each direction to create a frame-to-frame inconsistency reminiscent of cell animation. Much like the subtle wiggle effect in Worm’s typeface, the aim here was not to be particularly noticeable – if the movement had been large enough to be obvious, it is also likely that it would have been a detriment to legibility.

<figure>
  <img src="../assets/imgs/fig-40.jpg" alt="Concept plate for Ai-ght's typeface">
  <figcaption>Figure 40: Concept plate for Ai-ght's typeface, showing typographic inspiration, Mendoza's costume research and rendering, and a first draft of the caption style.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-41a.jpg" alt="Title card from the Comedy Central show Broad City, 1">
  <img src="../assets/imgs/fig-41b.jpg" alt="Title card from the Comedy Central show Broad City, 2">
  <img src="../assets/imgs/fig-41c.jpg" alt="Title card from the Comedy Central show Broad City, 3">
  <figcaption>Figure 41: Some title cards from the Comedy Central show, Broad City.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-42.jpg" alt="Ai-ght's finished typeface">
  <figcaption>Figure 42: Ai-ght's finished typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-43.jpg" alt="Ai-ght's Isadora patch">
  <figcaption>Figure 43: Ai-ght's Isadora Patch.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-44.jpg" alt="Production photo showing Ai-ght's caption style">
  <figcaption>Figure 44: Production photo by Taneen Momeni showing Ai-ght's caption style.</figcaption>
</figure>

## Gab

Gab is the Emcee of the group. He’s all about the attitude and the words, so I wanted his captions to feel brash and no-frills. I was drawn very early to this typewriter / label-maker aesthetic from albums like Ice Cube’s AmeriKKKa’s MOST WANTED. (FIGURE 45) Initially, I wanted to give the captions a background so that they could appear to stack -like Spray’s original concept -but instead of erasing the previous caption, they would keep it around, visible underneath the new one, and by having each caption appear in a different randomized rotation. Eventually, I found that this would not work as I had not thought about how that stacking works if other characters interject on the same surface -or whether the whole stack would migrate with Gab if he switched surfaces, or whether he would start from scratch every time he moved or started speaking after a break. Likewise, I found that the font’s larger default letter spacing meant that longer lines were needed to show the same number of characters if I wanted to avoid having more lines per caption. As all the speech bubbles in the set were much squarer, I either had to scale everything down and waste a lot of space making the type too small to read well, or square up the aspect of each caption, which looked weird when a background was used. Eventually, I cut both the background and stacking ideas but kept the randomized rotation, and a very slight rotation wiggle to keep them feeling alive and animated (FIGURE 46),.

<figure>
  <img src="../assets/imgs/fig-45.jpg" alt="Initial concept plate for Gab's typeface">
  <figcaption>Figure 45: Initial concept plate for Gab's typeface, showing typographic inspiration, Mendoza's costume research and rendering, and a first draft of the caption style.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-46.jpg" alt="Gab's finished typeface">
  <figcaption>Figure 46: Gab's finished typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-47.jpg" alt="The Isadora patch for Gab's finished typeface">
  <figcaption>Figure 47: The Isadora patch for Gab's finished typeface.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-48.jpg" alt="Production photo demonstrating Gab's finished typeface in use">
  <figcaption>Figure 48: Production photo by Emily Pan demonstrating Gab's finished typeface in use.</figcaption>
</figure>

## Nawmean

In Hip Hop Anansi, the character Nawmean is the goddess of Hip-Hop (and unbeknownst to the children, their mother). She never appears corporeally in the play, instead portrayed solely via voice-over (and for our production, captions too). When looking for inspiration for Nawmean’s typeface, I immediately thought of Lauryn Hill -the quintessential female rapper. The Fugees’ (of which she was a member) iconic album The Score (FIGURE 49) pastiches the poster and typography of the movie The Godfather, and this felt like it was hitting exactly the right level of divinity and playfulness, so I decided to include it in my design for her as well (FIGURE 50). In order to assist in highlighting her non-physical existence, and the way her voice filled the whole space, I opted to have her captions appear simultaneously on every surface at once (FIGURE 51). To help visually echo the reverb effect that was on the microphone of the actor voicing Nawmean, I added a light rays effect.

<figure>
  <img src="../assets/imgs/fig-49.jpg" alt="Nawmean's typographic inspiration, the album cover for The Fugees' The Score">
  <figcaption>Figure 49: Nawmean's typographic inspiration, the album cover for The Fugees' The Score</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-50.jpg" alt="Nawmean's final type treatment">
  <figcaption>Figure 50: Nawmean's final type treatment</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-51.jpg" alt="Production photo showing Nawmean's captions across all surfaces">
  <figcaption>Figure 51: Production photo showing Nawmean's captions across all surfaces. Photo by Taneen Momeni.</figcaption>
</figure>

<figure>
  <img src="../assets/imgs/fig-52.jpg" alt="Nawmean's Isadora patch">
  <figcaption>Figure 52: Nawmean's Isadora Patch</figcaption>
</figure>
