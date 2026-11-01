A step debugger for [Claude Code](https://claude.com/claude-code), in a pane beside the conversation. Set a breakpoint, let Claude run your code with test data, and step through it line by line while every variable, and what each line set, shows next to the code. No editor needed.

![clawd-debug in a real session: five test cases run and one fails; a breakpoint goes in cart.js, the failing case reruns alone, and stepping shows its total turn into NaN](https://raw.githubusercontent.com/itsomidho/clawd-debug/main/docs/debug.gif)

<sub>Recorded: a harness of five cases runs, one fails (an item without a quantity); with a breakpoint in `cart.js` the failing case reruns alone, and two steps show `line` and then `subtotal` become `NaN`.</sub>

Works with **Python**, **JavaScript (Node)** and **PHP**, including PHP inside a Docker container with Xdebug, such as a local WordPress site.

## In this wiki

- [Installation](https://github.com/itsomidho/clawd-debug/wiki/Installation): install, update, uninstall, and install problems
- [Usage](https://github.com/itsomidho/clawd-debug/wiki/Usage): what it shows and how to use it
- [Settings](https://github.com/itsomidho/clawd-debug/wiki/Settings): every option
- [How it works](https://github.com/itsomidho/clawd-debug/wiki/How-it-works): what runs, and where
- [Development](https://github.com/itsomidho/clawd-debug/wiki/Development): tests, working copies and releases
- [Changelog](https://github.com/itsomidho/clawd-debug/wiki/Changelog): every release

## The clawd family

| Plugin | |
|---|---|
| [clawd-statusbar](https://github.com/itsomidho/clawd-statusbar/wiki/) | A framed status bar under the prompt: context, usage limits with reset times, git state, MR/PR pipeline status, and Clawd frying an egg while Claude works |
| [clawd-tasks](https://github.com/itsomidho/clawd-tasks/wiki/) | A live task board: Claude's plan, and under each task the steps it took, how long it ran, the files it changed and the agents it started |
| [clawd-guard](https://github.com/itsomidho/clawd-guard/wiki/) | A safety net: stops risky shell commands, writes to secret files and leaked keys before they run |
| [clawd-notify](https://github.com/itsomidho/clawd-notify/wiki/) | Tells you when Claude is done or needs you: a desktop notification, a chime, and optionally a push to your phone |
| [clawd-git](https://github.com/itsomidho/clawd-git/wiki/) | A live git panel beside the conversation: the file tree, changes, colored diffs and the commit graph; marks what Claude changed, stages, commits and asks Claude to review |
| [clawd-logs](https://github.com/itsomidho/clawd-logs/wiki/) | Watches your project's error logs (WordPress debug.log, nginx, any log file): new errors show above the prompt, grouped, with a Fix button, and Claude hears about the ones its own work caused |
| [clawd-debug](https://github.com/itsomidho/clawd-debug/wiki/) | A step debugger beside the conversation: set a breakpoint, let Claude run your code with test data, and step line by line while every variable and line value shows |
| [clawd-rtl](https://github.com/itsomidho/clawd-rtl/wiki/) | Persian, Arabic and Hebrew in the conversation read right to left: Claude's replies and your prompts start on the right of the chat column, with side panels left in place |
