# Github Markdown Cheatsheet

A brief reference guide to key markdown syntax available to be used across the wiki.

----------------------------------

# Level 1 Heading

## Level 2 Heading

### Level 3 Heading

**Bold Text**

*Italic Text*

~~Strikethrough Text~~

**_Bold and italic text_**

**Bold and _nested italic_ text**

<sub>Subscript</sub> Text

<sup>Superscript</sup> Text

>Quoted Text

Single Line Code Blocks

 `<sampleCode>Sample Codeblock<sampleCode/>`


Fenced code blocks
```
void main() {

	while (1) {
		pcf_device_update();
	}
}
```

Syntax Highlighted Code Blocks

```C
void main() {

	while (1) {
		pcf_device_update();
	}
}
```

Lists
- Variable A
- Variable B
- Variable C

Nested Lists
- Variable A
    - Variable B
        - Variable C

Alerts

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

Tables
| Left-aligned | Center-aligned | Right-aligned |
| :---         |     :---:      |          ---: |
| git status   | git status     | git status    |
| git diff     | git diff       | git diff      |


Mermaid Flowchart

```mermaid
graph TD;
    A-->B;
    A-->C;
```

Mermaid Class Diagram

```mermaid
classDiagram
Class01 <|-- AveryLongClass : Cool
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 --> C2 : Where am i?
Class09 --* C3
Class09 --|> Class07
Class07 : equals()
Class07 : Object[] elementData
Class01 : size()
Class01 : int chimp
Class01 : int gorilla
Class08 <--> C2: Cool label
```

Mermaid Git Flow

```mermaid
  gitGraph
       commit
       commit
       branch develop
       commit
       commit
       commit
       checkout main
       commit
       commit
```

Mermaid Gantt Chart

```mermaid
gantt
dateFormat  YYYY-MM-DD
title Adding GANTT diagram to mermaid
excludes weekdays 2014-01-10

section A section
Completed task            :done,    des1, 2014-01-06,2014-01-08
Active task               :active,  des2, 2014-01-09, 3d
Future task               :         des3, after des2, 5d
Future task2               :         des4, after des3, 5d
```