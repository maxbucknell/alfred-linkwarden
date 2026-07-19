A linkwarden client for alfred.

[Download Here](https://github.com/deafmute1/alfred-linkwarden/releases/latest/download/Linkwarden.Search.alfredworkflow)

Requires: Python. Tested on Python3.9+.

## Python Setup

This workflow does not work on macOS system Python because of an issue with openSSL. To fix this, you must install Python from [Python.org](https://www.python.org/downloads/). If you know what you're doing, you can install Python via Homebrew.

To install Python, download the macOS installer and run through the steps. Only download and install this extension after performing this action, or it will not work.

### Fixing After Install

If you installed this extension without installing Python first, the workflow may silently fail. If this happens, open the Alred Preferences, and go to the "Workflows" section. From there, Command-click on the Linkwarden workflow, and select "Open in Finder". In the opened directory, remove the "env" directory that is there.

Once Python has been installed as above, re-run any of the Workflow commands to refresh the environment configuration.

## Setup 
1. Ensure you have followed the instructions above to install Python
2. Set linkwarden API key 
3. Set instance URL
4. Optionally change keywords, or set up optional keyword for a specific collection.
5. After install, please run any command and allow the script some time (>1 min) to install dependancies in the background before it will display results on subsequent uses.

## Usage 
To display/search all links: `lw {query}`
- To open in browser, return the link.
- To delete a link, use `Shift` modifier
- To open a preserved version on your linkwarden server use `cmd/⌘`.

To display/search all collections: `lwc {query}`
- You can display/search each collection by returning it. The contents of each collection are searchable and have the same modifier options as `lw`
- You can open the collection in your browser with `cmd/⌘` modifier

To add a link: `lwa {url}` (or via universal action "Add to Linkwarden")
- After entering the URL, you will be asked to select a collection to add the link to.

You can search/display a collection via a custom keyword. 
- The "id" is the nmumber at the end of the url when you navigate to that collection in the Web App. 

This workflow supports some special meta "magic" arguments. To view them, use `lw workflow:help`. To force the workflow to check for and install updates, use `lw workflow:update`. 

## TODO
- Download and display favicons? - expensive
- Show generic icons for collections, links and each preserved format
- Refresh Script Filter after deleting item.

## Release Checklist
- [ ] Test all three commands are working still. 
- [ ] Update `__version__` string
- [ ] Delete `workflow/env` folder 
- [ ] Export workflow from Alfred Workflow Editor. 
  - [ ] Copy README 
  - [ ] Copy Version
  - [ ] Export workflow file
- [ ] Push and create git tag for version
- [ ] Make GitHub release and upload `Linkwarden.Search.alfredworkflow`
