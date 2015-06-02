**[Back to EOWG Wiki home page](https://www.w3.org/WAI/EO/wiki/Main_Page)** | [Back to components gallery home page](../wiki)

## Needs

* A system for managing user accounts (most likely based on W3C LDAP)
  * Could be based on WordPress
    - Advantages:
      - it’s already integrated with W3C accounts in the CGs
      - the backend is very accessible
      - the frontend should be easily accessible as well
      - it is easy to extend
      - a lot of people know their way around WordPress
    - Disadvantages:
      - needs to be updated regularly
      - comes with some additional baggage that we don’t use
  * Or some self-made system
    - Advantages:
      - tailored to our needs
      - lean
      - more focused
      - more difficult target for security exploits
    - Disadvantages:
      - more work, especially integration with the W3C accounts
      - everything needs to be done by us
      - the one who creates the system is the (only) one who knows how it works
* Repositories could have a `.components-info` [working title] file with detailed information, much like [package.json files](https://github.com/w3c/wai-wcag-quickref/blob/gh-pages/package.json)
* Linking to Github might be another possibility
    - We could query a lot of information from Github using its API, including (to display for information purposes)
      - Date of last change
      - Number of open issues
      - Github Repo owner information
      - [… more possibilities below …](#possible-github-data-that-can-be-used)
* [Eric — I have the feeling that we don’t really need this.] Some members of the community would be trusted parties, so if they vote for or against something that would carry more weight than from others.
* Notifications via e-mail/on the Website (Digest once a day)

## Functionality

A list of functionality that should be present:

* Submit component
* Update component
* Remove component
* Vote on component (Either 5 stars or up/downvote or just “like”?)
* Add comments to components
* Download component
* Have different versions of components
* View components
* Sort/filter components

## Possible Github data that can be used

* Activity data
    - Pull requests
    - Open issues
    - Closed issues in the last few weeks (as a ratio to the overall issues)
* Collaborators
* Submitter profile information
* Stars & Forks
