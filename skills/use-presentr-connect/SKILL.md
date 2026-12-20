---
name: use-presentr-connect
description: Use when the user is about to talk in person with someone who speaks another language (a school office, a front desk, a clinic reception, travel) and wants Presentr Connect to interpret on their phone. Covers what to send to prepare_translated_conversation and how to hand the user the link.
---

# Set up a translated conversation with Presentr Connect

Presentr Connect interprets an in-person conversation on one phone. This tool prepares the conversation and returns a link; the conversation itself does not happen in the chat.

## 1. Collect what the user gave

- `your_language` (required): the language of the person who will hold the phone. It must be one Connect can speak.
- `their_language` (required): the other person's language. Different from `your_language`.
- `conversation`: `voice` (default) or `text`. Choose `text` when the user prefers typing or is somewhere quiet; nothing is spoken unless they play it.
- `occasion`: `school`, `front_desk`, `travel` or `other`, when it is clear.
- `glossary`: up to 20 names and terms for this conversation, each in both languages, with a short note: the ones the user mentioned, and common terms of the occasion that are certain to come up (for example "teacher" at a school office). No ID numbers, phone numbers, web addresses, health details, or personal details the user did not mention.

If a language is unclear, ask which one. Don't ask for anything else first.

## 2. Call prepare_translated_conversation

Call it once. It returns a link, the two languages and what each can do (spoken, heard and shown, or typed), voice or text, the number of glossary entries and when the link expires.

## 3. Give the user the link

Tell the user the setup is ready and give them the link to open on the phone they will use, within one day. Say that on the phone they check the setup and choose which glossary entries to keep, and that Connect needs an account. Mention a language in Beta, and a language that is typed and read rather than spoken. The link works once; they shouldn't share it.

Don't interpret the conversation in the chat, and don't present Connect as a replacement for a qualified interpreter in medical, legal or emergency situations.

## Errors

- `unsupported_language`: say which language Connect doesn't support and offer the closest supported option.
- `invalid_input`: fix the arguments (for example, drop a glossary entry with a phone number or web address) and call again once.
- `busy`: tell the user to try again in a few minutes.
- `unavailable`: say it couldn't be prepared right now, and that they can start a conversation directly on Presentr Connect's website.
