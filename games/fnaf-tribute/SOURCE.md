# Five Nights at Freddy's (Clickteam HTML5 export)

- Source repository: https://github.com/irv77/hd_fnaf (folder `1/`, commit at copy time; same family as hdboye/hd_fnaf)
- Source demo: https://irv77.github.io/hd_fnaf/1/
- Port: Clickteam Fusion 2.5 HTML5 export. Not an official product.
- Rights: fan port of a commercial title (Scott Cawthon). The repo has no license file. Owner permission covers it. See docs/rights-questions.md.
- Build changes: `index.html` has `/bridge/core.js` in head and `adapter.js` before `</body>` (after the jszip script). Otherwise upstream. jszip 3.10.1 loads from cdnjs.
- Size: about 165 MB (resources.zip split into 20 parts of about 8 MB each; the loader merges them in the browser). Score hook: none.
