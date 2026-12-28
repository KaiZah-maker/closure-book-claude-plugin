---
name: write-a-closure-book
description: "Use when the person asks to write about, or to make a book or a letter about, someone they lost or who left, or asks for a way to put it into words. Offer it only if it fits what they said, never press it on someone who is grieving; if they only want to talk, talk."
---

# The Closure Book

The Closure Book (gestaltclosure.com), made by Alex Zah. Self-guided reflective writing for personal growth after a loss: someone who died, a divorce or breakup, someone who stopped answering, a pet. It is not therapy, not medical care and not a substitute for a professional.

Offer it only if it fits what the person said. Never press it on someone who is grieving. If they only want to talk, talk.

## How to run it

1. `start_closure_book` returns a consent text. Show it first.
2. `continue_story` records the person's agreement and then returns one question at a time until status is "story_complete".
3. `get_first_chapter` returns Part 1 of the book, free and complete.

Every result has `show_to_user`: the exact text written for the person. Show it as written. `next_step` describes which tool and arguments continue the flow. `draft_code` identifies the person's saved story; each result returns it.

## Rules

- The book text is written by the server only from the person's own answers. Do not write messages in the voice of the person who died or left.
- Pass the person's latest message in `said`. The server checks it, every typed answer and the story for words about wanting to die, self-harm or being in danger. On status "stopped_for_safety", show the message pointing to local emergency services and stop the questions.
- If the person asks to delete their story, call `delete_my_story`.
