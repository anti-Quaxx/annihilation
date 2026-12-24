# annihilation

This website is created with the sole purpose of advertising my STEM Racing Team, Annihilation. Currently, it's not very well optimised for mobile devices (I will fix this after I get a good desktop layout sorted) however appears sensibly porportioned on my laptop screen.
As of now, I have left most of the page links blank as I need to decide whether to make one large page, all seperate pages or a mix of both (I'm leaning towards both, with seperate pages for contact us and the gallery).

The website features a back background, and I have used a mix of navy and yellow for the decorative colours. I have used white for text as it provides high contrast against the mainly dark website. Yellow has been used sparingly as it is an accent colour on our team's logo.

I have used flexbox elements to make optimising the display for smaller screens easier in the future.

I have used the fonts Fugaz one and Barlow. Fugaz one if (from what I believe) alright to use for business purposes (technically the team isn't a business, but I wanted to avoid any troubles legally) and replicates our font on the logo quite closely. I used Barlow for a more readable font in the footer.

When colouring in the header and footer, I decided to use a gradient as this looks less flat than a solid colour. From what I've seen in other STEM Racing websites, it just tends to look nicer in general.

I've made use of using margins to reposition elements as opposed to manually shifting stuff around using positioning as, when I get around to optimising the website for smaller screens, this prevents less favourable display errors (such as clipping out of the screen). One exception to this has been for the logo.

I wanted to have a smooth animation that enlarges links when hovered over. The problem I had with this was that, because <a> is an inline element, transform would not apply to it. To solve this issue, I've changed the links to inline-block elements.

Clicking on the social media icons in the footer allows you to be taken to the team's social media accounts. I have used noopener and noreferrer to decrease the risk of malicious activity (such as anything intercepting the user when clicking on the links)

I have used many classes as some specific areas required specific positioning to fix a readability issue or a positioning issue.

I have hosted my website on github pages, and should work using the given link.

The footer meets the header as of now, but will move when I add content to the main page.