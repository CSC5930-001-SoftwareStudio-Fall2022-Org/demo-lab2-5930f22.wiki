Some points to note:
* Each wiki itself **is a** repository
* Wiki entries use _GitHub-flavored markdown_.  You received a small booklet with markdown tips.  The *.md file type signifies markdown.

Images can be added in several ways, as shown in this article: https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content

One option is to include the image in the wiki repo and use a relative reference.

To do this, clone the wiki repo locally.  Note that you have to use Git command-line, as GitHub Desktop doesn't support cloning wikis.  
Example:
git clone https://github.com/CSC5930-001-SoftwareStudio-Fall2022-Org/demo-lab2-5930f22.wiki.git

Add an `"images" subfolder, and add your images to it.  

Commit and push - but note that GitHub wikis still use "master" as the default branch.  So when pushing your commits to GitHub, use: git push origin master

From the wiki page where you want to add the image, use a relative reference:  
`![Alt text](./images/my-image.jpg "Title for image (optional)")`

Example:
![Cat with remote](./images/phobos-remote.jpg "Binge Watching?")

