## My Former Umich.edu WebSite

**This is my former website at umich.edu**. As of sometime in 2024, they
decided to remove the AFS system, so it got deleted when that system
went away. They were kind enough to zip up my files so I could download
them before they disappeared. I never expected it to stay up for 25
years, but it did, and that was mostly due to the university keeping
our accounts going.

My umich.edu website was where I put many of the **Perl programs** I
wrote over the years. They still work, as far as I can tell. Some
were for my job at ICPSR (Inter-university Consortium for Political
and Social Research at UM) when I worked there. We were always getting
new research study data submissions to add to the archives there. But
there were many checks and much documentation creation to get the study
data fully described. This included creating SAS and SPSS programs to
read the study data to make it useful for users. You'll see a few Perl
programs that were used for those tasks.

At some point, I learned about **FIGlet, a program to create large
letters from ASCII characters**. There is an area of this site devoted
to FIGlet fonts, including ones I either created or converted. When
USENET was a busy place, there were ASCII-art groups. Occasionally,
someone would post a font they had created, but didn't have the time
or experience to convert to a FIGlet font, often I'd take on the
conversion. Some fonts came from email signatures that included ASCII
art letters. Those would take more effort because they were often
missing most of the alphabet.

**July 6, 2025**: Since uploading it to GitHub, I've been going through
all the 404 errors and trying to find if the sites relocated to 
different servers or if they just disappeared into the ether. Some sites
are still out there, so I linked to their new locations. Other sites are
gone. I initially marked them in the HTML as "bad link" while I searched
for replacements. If I couldn't find a replacement link, the link was
deleted, and I tried to find newer, existing links.

Many projects that used to be accessible from personal servers,
university accounts, or commercial server accounts have moved to
SourceForge and GitHub in the past 10-20 years. If I can find them, I've
been updating my links. The Internet Archive was also a big help in
finding old material.

Some the of software archives are completely gone, but some had mirrors
that are still available, so I've added those mirror links. How long
they'll continue to work is anyone's guess. Currently there are only
two archive links, so this page needs more help.

It is interesting to see how links and information degrade over the
decades. As we all know, the WWW is often very impermanent. Even
when this site was being managed regularly, links would turn up not
working after a few months and need to be replaced. Also interesting
is that some websites still operate after all this time with similar
content. This varies by subject area. Things like my Figlet and Vim
pages have many bad links. But the statistics links were relatively
unscathed by bit rot (including stat packages). Fads come and go but
math is math.

**July 13, 2025**: I began converting to HTML5 format for the web pages.
It's going to be a big task, even if switching from font to span is
easy. 

**July 15, 2025**: HTML5 conversion has been completed in the vi pages
and is mostly done in the Perl pages. Plenty more to do.

**July 18, 2025**: HTML5 conversion is mostly done for the first pass
through everything. I'll still be tweaking as I review things.
One thing I found interesting was that the statistics links had a high
proportion of working links compared to other domains.

**July 21, 2025**: Running out of HTML5 tweaks for lingering issues
in HTML5.

**July 30, 2025**: I'm checking html files with tidy5 and fixing any
warnings and errors. At this point, every file is passing the tidy5
tests for HTML5. This doesn't mean it looks good, though.

**August 2, 2025**: I'm going through the web pages again and fixing
formatting issues. These issues are not such that the page can't
be read. They are more likely to be spacing and horizontal rule placement
issues. I've found at least two dozen such issues and will likely find
other issues along the way. I'm still finding one occasionally that
needs to be converted to HTML5, but they are getting scarce.

**August 3, 2025**: I finally found the zip file of my site
that I downloaded. I was cleaning up duplicate and old zip files in
my Downloads directory and there it was. So now, other than HTML5
conversions, I'm looking at old pages and seeing if there is any content
missing on this site. It's quite a bit easier than sifting through the
WayBack Machine outputs, but now I have the actual code. If I need to do
something the same way, I can do so easily. The big thing will be seeing
if there are any pages that I don't already have.

**August 13, 2025**: I am at the point where I'm tweaking content and
formatting occasionally. The HTML5 conversion is done and validated
by tidy5. I added more Perl programs to the site. I verified the site
with google. And I added a sitemap.xml file. I'm hoping that helps
Google find these pages. I worked at getting Google to index my pages,
but it is either glacially slow or not being done. I submitted a few
pages manually from the Google Search Console, asking for indexing, and
that helped. I was able to get to three pages via a Google search, so
hopefully the rest of it will get indexed.

**August 15, 2025**: I've added more Perl programs to the Perl page.
Whether they are useful to you, depends on what kind of work you do
and what your needs are. There are programs like cktb, which checks
for trailing blanks on the lines of a file or program. Or detab, which
can be used to replace tabs with spaces two different ways. Deblank is
another one, which coverts multiple blank lines in a file to single
blank lines. Finally, I added qscan, an update of the 40scan program
for finding the lengths of quoted strings in files or programs with the
ability to set a line length via the command line.

**August 25, 2025**: I've been working on the otherfonts.html page,
adding buttons for previews. This allows opening one preview or several
and comparing on the same page. To close the preview, click on the
preview button again. No need to leave the font list page and come
back. One thing this has been good for is finding minor issues in font
sample files, and typos in URLs. Things are getting better as I go down
the list.

**August 26, 2025**: otherfonts.html is updated for preview dropdowns
now. Click the button and a preview appears. Click it again and the
preview goes away. I may work on the spacing at some point, but all
seems to work as expected. If I need different example phrases on 
this page, they can be easily added because the code is reading a
text file.

**August 29, 2025** I've updated the figlet pages for content. Many
broken links are now commented out or replaced with good links. It's a
process. I did get the link to my Figlet site updated on the main
Figlet site.

**September 6, 2025** I've been trying to get google to index some
of the main pages on this site. And I've been adding code to help
with mobile viewing and accessibility. Some of the pages probably
won't index, unfortunately. I don't have a lot of graphics and
I don't write a novel on each page.

**September 20, 2025** The push in the past week or so has been to
convert Perl programs from old-style FileHandles to lexical file
handles that don't require the FileHandle module. Once this process
is done, the only module needed by any of my Perl programs will
be GetOpt::Std, which is part of the core Perl install. 

cktb.pl was originally difficult to get working even though it is short.
And I do remember working on this 25 years ago. This was due to using
Perl's format facility on one of the two outputs from the program. I
distinctly remember the amount of experimentation with the timing of
write statements it took to get it working at all. It would be easier
without the output formats.

So...this time I decided just use print and printf statements instead of
Perl formats. This program produces two reports: a summary report of a
few lines, and a detail report of every match found. It always did this.
Now it does it with page numbers and titles on the summary as well as
the long, detailed listing. Page 1 had to be handled separately because
there is no line number information at that point and it's the start of
the detail listing.

**November 23, 2025** At this point, most of my web pages are as up to
date as I can get them. What really needs to be done is to add new content.
I'm still adjusting spacing, correcting grammar, etc. but that's normal
for web sites, even new ones ("tweaking").

**March 22, 2026** I've spent the last several weeks running every html
file through the w3.org html validator. This led to many minor fixes,
but it also found some missing end tags and issues like that. Some of
these pages are over 20 years old and have suffered through many changes
(content and links have been updated over the years). I had to fix some
pages because they got un-indexed by Google.

All html files pass the w3.org validator now.  My python pages have been
on the site starting Feb 24, 2026. I'm still working on them. The latest
one is detab.py (see detabpy.html).

**April 11, 2026** Today I uploaded a new page, pspp.html which is about
the free statistical software PSPP. I'm still adding to it but it's in
a readable and usable condition already. The main things about it is it
covers multi-record hierarchical files, merging files in PSPP, and I run
GET DATA and compare the results to DATA LIST FREE.

**June 1, 2026** I've continued to work on the pspp area. Google's
search responses were not good initially. Too many topics and no clear
purpose to the page. So, I split out the multi-record material to a
new page. That was the most complicated part of the pspp.html page
and different from almost everything else. Results on Google search
improved for a while, then went down again. I determined that having
statistical procedures was confusing Google so I moved those to a new
page, pspp_analysis.html.

**June 7, 2026** I split pspp_analysis into two pages: Exporatory
commands and Inferential + Modeling commands. Now I have
pspp_analysis.html and pspp_analysis2.html (leaving room for other
analysis pages, if needed). That helped Google's classification a
little. Then I changed the titles and header information from "Analysis"
to "Methods" since "Analysis" is an ambiguous term, while "Methods" is
not so much. I've spent a lot of time lately trying to get Google to
recognize my pages and classify them correctly.

At this point I'm hoping Google can figure these pspp pages out correctly.
I'd rather not put each topic in a separate page.

It does little good for me to put these pages up, to help people, if no
one can find them in a search. Hence, I'm spending way too much time
trying to teach google what the pages are all about and trying to get 
them indexed.

**June 9, 2026** At this point, things are settling down again. New
pages take time to get recognized by Google, and it takes time to get
them tweaked so they show up reliably in searches. It's all a process.

**July 22, 2026** I started working on a pspp matrix page. I'm hoping
to create a program that can create statistics from pspp output.

**August 8, 2026** I'm having issues getting the pspp_matrix.html file
to index on Google.  It has been denied 4 times in the last 3 weeks.
I re-submitted it today after changing it significantly to have more
"How To" headers. I really wish I could write like I like and not have
to modify pages to meet Google's idea of what is indexable.

**August 9, 2026** I added a new section to pspp_analysis2, the Wilcoxon
Signed Rank section was extended to add the One-Sample Wilcoxon test,
which is a special case of paired samples. pspp_matrix.html has been
denied indexing 5 times now. I've been submitting it once a week.
I also got my style sheet set to wrap the menu at the bottom of the page
when it's viewed on cellphones, so the menu should be completely visible
now.

**August 16, 2026** pspp_matrix.html finally got indexed, so it's 
searchable on Google now.

**October 13, 2026** pspp_matrix is renamed to pspp_utils. It's been
updated to make it easier to read and move most of the matrix and math 
to an appendix.  It starts with utilities now.

**October 30, 2026** pspp_graphics.html has been indexed and on the
site for about a month now and is starting to get clicks and impressions
finally. pspp has lots of plots, graphs, and charts but they are often
part of a procedure rather than in a Graphs menu.

**December 16, 2026** pspp_nonpar.html has been created from the 
nonparametric materical in pspp_analysis2.html. Google was getting
confused about pspp_analysis2 and I was getting a lot of nonparametric
queries. So I created a nonparametric page. 



