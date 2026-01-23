# Purpose of document
The purpose of having a list of Standardized List of Keyboard Navigation & Operation Keys and Techniques is threefold:
1. As a place for new keyboard-only users to learn about all the common keys and techniques used for navigating and operating web and other content while using only a keyboard (or alternate keyboard)
1. For people developing web-pages and other software - to encourage them to support navigation using these standard keyboard navigation and operation keys and techniques
1. When authors use other techniques beside these, they are required to document what those other keys or techniques are, either on the page or in a page/view that the user will see before they get to the page.  This list lets them know which keys/techniques they do not need to describe. 

This list will be reviewed and updated until WCAG 3 is released.  It will then be locked with regard to requirements.

Over time additional techniques may be added if they become common and are supported widely in browsers and AT. However, this is expected to be rare.  
**NOTE:** If any techniques are added at a later time - it would only make it easier for authors to pass - since all older pages would pass automatically if they passed before the addition.

# Standard Keyboard Navigation-Operation Keys 
The following keys (all of which that are present or typeable on most standard keyboards) are defined as the “Standard Navigation-Operation Keys”
* **TAB** 
* **ESC** 
* **RETURN** 
* **SPACEBAR** 
* ***SHIFT** 
* ***CTRL** 
* ***ALT/OPTION** 
* ***COMMAND/WINDOW/SUPER** 
* **4 ARROW KEYS  (up, down, left, right)**
* **ALPHA-NUMERIC KEYS - IF:** 
   * **COMBINED WITH A STANDARD MODIFIER KEY**
   * **OR IN "Hint-JumpQuick/ActionJump" mode**

**NOTE 1: STANDARD MODIFIER KEYS** are those keys marked with * above

**NOTE 2: "Hint-JumpQuick/ActionJump Mode"** is a mode where single key presses are not accepted by any input field on the page but instead will jump to or activate an information popup or an different interactive element on the screen

# Standard Keyboard Navigation-Operation Techniques
Only the following navigation techniques, which can be issued from all standard keyboards with simple single or key combinations without any timing requirements and which use only the following keys, which are present on all standard non-pointer-based keyboards (the Standard Keyboard Navigation-Operation Keys)
- **Tab**
  - moves you forward to next interactive element
  - If in a text field it may enter a TAB in the text or it may indent text or bullet
    - (in this case CTRL-TAB or ESC then TAB is used to move to next actionable item) 
- **ShiftTab**
  - moves backwards to previous actionable element
  - If in a text field it may reduce indent of text or bullet
    - (in this case CTRL-TAB or ESC then TAB is used to move to next actionable item) 
- **ArrowKeys**
  - move you forward and backward (or up and down) within a group of selections after you have entered a group or control (e.g. dropdown list)
    - move you up or down in a list or dropdown
  - move you back and forth (or up and down) in a text field
  - move you around in a table, tree, or grid
  - move slider back and forth after having selected/entered it
  - Open a menu with down arrow and open submenus with right-arrow
  - In some environments (like iOS apps), move keyboard focus to interactive elements within content sections - within these sections, these may often not be reached by tabbing
- **CTRL Tab + Shift CTRL Tab**
  - In some environments like Android apps, often needed to move (back) to other sections - like getting back to the header
  - In other environments like iOS apps, CTRL Tab / CTRL Shift tab may be the only way to focus interactive elements within content sections focused by tab
- **Home, End**
  - Home moves keyboard focus to the first keyboard focusable item, End moves keyboard focus to the last keyboard focusable item in a component.
- **SpaceBar**
  - Activate item which you are keyboard focused on (unless you are in a text entry field in which case it types a space).
  - toggle “toggle controls” on and off
  - When used in a text field, the spacebar moves the cursor forward around one character or line at a time. 
- **Using Tab to Cancel a SpaceBar Activation**
  - If you press the spacebar down on a “key-up” item and then hit tab while holding it down it will move off of that item without activating it.
- **Enter/Return**
  - **(???)** Activates item you are on
  - **(???)** Activates the default button on page or dialog (e.g. submit, or OK)? 
- **CTRL-Enter/Return**
  - (anything here?) 
- **Escape**
  - Exit or deselect something you have entered.
  - Close a popup, (modal) dialog tooltip
  - NOTE: a keyboard equivalent for ESCAPE is available even with keyboards that lack a dedicated escape key. (e.g.,control-[ or command-[ ) 
- **CTRL-/** or **CMD-/** or (when not in a text input field) **QUESTIONMARK**
  - Show Keyboard Shortcuts 
- **(???) CTRL-TAB** 
  - Moving between groups 

**(???)** indicates question about this item 

> **REQUEST TO READERS** 
> Please suggest any other keyboard navigation or operation commands that are BOTH commonly used and commonly supported by user agents, including assistive technologies.


**NOTE 1:**  Some of the commands listed in ARIA are not “**Standard Keyboard Navigation & Operation Techniques**” if not listed above because a) they do not use keys present on all keyboards or b) are not commonly known.  
- They can be additional ways to do something **(see Note 3)** but do not qualify as **Standard Keyboard Navigation & Operation Techniques** for use here) 
- (https://www.w3.org/WAI/ARIA/apg/patterns/, https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface)

**NOTE 2:** Other common keyboard techniques for navigation-operation that would _**not**_ qualify for the list above or table below because they do not exist on all keyboards are:  **
* Ctrl+Home 
* Ctrl+End
* F6 (to navigate between frames)
* Shift+Home 
* Shift+End  **

**NOTE 3:** Providing additional shortcuts to allow faster access when the user is familiar with them and has the necessary keys on their keyboard is fine and helpful as long as all functionality is also achievable using the **Standard Keyboard Navigation & Operation Techniques**. 

## INSTITUTION SPECIFIC SHORTCUTS
If content is only viewable within a certain institution (e.g. an intranet) then keyboard navigation techniques that are commonly known and used in that setting, and everyone in that setting has devices with the necessary keys, could be used in the content without further documentation since they would be “Standard Keyboard Navigation-Operation Techniques” for that setting.
* For example on an intranet at a company.
