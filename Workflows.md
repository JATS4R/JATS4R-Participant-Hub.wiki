## High level workflow

[[high-level-workflow.png|width=500px]]

_[Edit this diagram [here](https://drive.google.com/open?id=0B8n-nWqCI5WmenVvQ3hpWDR3V00&authuser=0)]_

Our workflow will be to iterate through a list of areas in the [JATS standard](http://www.niso.org/apps/group_public/document.php?document_id=10591), the [JATS documentation](http://jats.nlm.nih.gov/) and the [PubMed Central Tagging Guidelines](http://www.ncbi.nlm.nih.gov/pmc/pmcdoc/tagging-guidelines/article/style.html) where we can improve tagging standards and practice.

For each element, we will 

* review existing practices,
* agree on best practice, 
* issue [[draft recommendations]], 
* invite community feedback,
* issue formal recommendations, implement tools to help publishers identify whether their XML is compliant, 
 and disseminate best practice tagging guidelines, 
* publish reports on compliance - where it can be determined. 

We are currently assembling our initial set of areas that we want to focus on, and we will publish those here. 


## Detailed procedure for new topics

For each new topic that the group decides to address (see the [prioritization
list](https://docs.google.com/spreadsheets/d/1wBqpxzCE-42u-pfXWl6Y4_zRKDa8UY4eruumlPg6B6g/edit)):

* Define a "slug" for the topic. This is a simple hyphen-delimited, lowercase name;
  e.g. "math", "author-metadata'.
* Create a "draft recommendations" page on the wiki.
* Create a new Markdown file in the [elements repository](https://github.com/JATS4R/elements),
  using the slug name.  E.g. "math.md".
* Create a new GitHub issues label for this topic.
* Create GitHub issues as needed, and invite participation

## Detailed procedure for releasing new recommendations

* Through GitHub issues and collaborative editing, get consensus on a set of topics/recommendations
* When there's a set of recommendations that are a candidate for release:
    * Decide on a new release number.  E.g. "1.3".
    * Create a branch of [jats4r.github.io](https://github.com/JATS4R/jats4r.github.io) called
      "1.3-rc" (release candidate)
    * Copy the latest schema files into a new directory, schema/1.3, and commit them.
    * Make the changes to those, creating new .sch files for each new topic
    * Change bin/setup.sh to set JATS4R_LATEST_VERSION to "1.3"
    * Run bin/process_schematron.sh to produce the new version's XSLT
    * Migrate the draft recommendations from the wiki into full-fledged github pages Markdown files.
    * Fork the repo to a user account, create a gh-pages branch from the original's 1.3-rc branch,
      and push that up. It should then be viewable from, for example, http://klortho.github.io/jats4r.github.io/
    * Create a pull request from jats4r.github.io/1.3-rc to jats4r.github.io/master, and invite votes.
      In the comments on the pull request, add a link to the user account site, where people can try
      things out.
    * Send an email to the
      mailing list, with a pointer to the pull request, and asking for up/down votes and discussion
    * When a quorum of votes has been gathered, merge the pull request