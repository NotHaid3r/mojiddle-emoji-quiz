MOJIDDLE EMOJI QUIZ - a skill for Claude
========================================

Makes "Guess the ___ by Emoji" quiz Shorts (countries, flags, animals, movies and more) with voiceover, music,
sound effects and game-show animation. Everything is rendered by code on your own computer.


WHAT IS IN THIS FOLDER
----------------------
  mojiddle-emoji-quiz.skill   the skill itself (install this)
  example-video.mp4           what a finished video looks like
  README.txt                  this file


WHAT YOU NEED
-------------
  - The Claude desktop app (the Code tab) or Claude Code
  - Python 3.10 to 3.13     https://www.python.org   (on Windows, tick "Add Python to PATH")
  - About 1 GB of free disk space
  - An internet connection for the first setup (the voice model is about 350 MB) and for new emoji


HOW TO INSTALL
--------------
  1. In the Claude desktop app, open Settings, go to the skills section, and add  mojiddle-emoji-quiz.skill
     (in Claude Code: unzip the .skill file - it is an ordinary zip - into your  .claude/skills  folder).
  2. Start a new session in an empty folder and say:   make an emoji quiz short
  3. The first time, Claude creates a studio folder and sets everything up. Let it finish.


HOW A VIDEO IS MADE
-------------------
  1. Claude asks for your channel name (first time only).
  2. Claude suggests five puzzles with their answers. You approve.
  3. Claude makes the voiceover, checks some frames and renders the video.
  4. You get the video, a title, a description and a pinned comment with the last answer.
  5. Watch it once with sound, then upload.

To make more, just say:   make the next video, guess the flag
