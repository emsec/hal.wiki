The **Log Widget** provides a live view of the HAL log. The information is split up into different channels depending on their category like _core_, _python_ or _gui_. The information can be filtered by selection either a specific channel or the _all_ category in the drop-down list in the toolbar of the widget; the label next to it shows the channel currently displayed. The widget does not show channels in which nothing has been logged yet, so new channels may appear while using HAL. Typing the name of a channel into the drop-down list and pressing <kbd>Enter</kbd> adds that channel to the list.

The toolbar provides further filter options:
* The magnifying glass toggles a search bar. Only messages matching the search text are shown; the search options of the search bar allow to enable _Exact match_, _Case sensitive_, or _Regular expression_ matching.
* The checkable buttons _Debug_, _Info_, _Warning_, and _Error_ select which severities are shown. Their state is remembered for the next session. Critical messages are always shown.
* _Mute all_ unchecks all severity buttons, _Show all_ checks all of them and switches to the _all_ channel.

Everything a Python script or command prints (stdout) as well as Python errors is also written to the _python_ channel. Conversely, messages that the HAL core logs while executing Python code (e.g., errors reported by the Python API) are only shown here and in the terminal, not in the [Python Console Widget](Python-Console-Widget).

![Log Widget](https://github.com/emsec/hal/blob/master/wiki_images/logger/logger.png)

# See also

- [GUI](GUI) — the widget layout the log is docked into
- [Reporting Bugs](Reporting-Bugs) — the log is what a useful bug report is built from
- [Python Console Widget](Python-Console-Widget) — where errors from your own scripts appear
