# Presentr Connect for Claude

Presentr Connect is a live interpreter on one phone for two people in the same place who speak different languages: at a school office, a front desk, a clinic reception, or while travelling.

Tell Claude who you're about to talk with. Claude prepares the conversation in Connect: your language and theirs, whether you'll talk or type, and a short glossary of names and terms that will come up, each in both languages. You get a link to open on the phone you'll use, where you check the setup and choose which glossary entries to keep before anything is added.

In a voice conversation Connect hears each person, translates each turn both ways, shows it in both languages, and speaks the translation in the languages it can speak (16 of its 31). In a text conversation both people type and read the translation, and nothing is spoken unless they choose to play it.

## What this plugin contains

- **MCP server:** `https://connect.presentr.me/api/mcp/claude` (remote, Streamable HTTP, no authentication). One tool, `prepare_translated_conversation`.
- **Skill:** `use-presentr-connect`, which tells Claude what to send to the tool and how to hand you the link.

The plugin runs no local code and installs nothing.

## What is sent, and where

When Claude calls the tool, it sends Presentr Connect only the two language codes, voice or text, an optional kind of occasion and up to 20 glossary entries it drafted. Your chat history is not sent. Connect stores the setup for at most one day behind a one-time link, then deletes it. Request logs keep metadata only (time, client name and version, outcome) for 30 days. Details: [privacy policy](https://connect.presentr.me/privacy#assistants) and [your data](https://connect.presentr.me/data).

## Account and pricing

Connect runs in the phone's browser, not in the chat, and needs a Connect account. New accounts get 10 free minutes once their email is verified; after that a pass or a monthly plan, bought on [connect.presentr.me/pricing](https://connect.presentr.me/pricing) (US billing addresses).

## Limits

Connect needs an internet connection. It is for everyday conversations and is not a replacement for a qualified interpreter in medical, legal or emergency situations.

## Support

[connect.presentr.me/support](https://connect.presentr.me/support) · Presentr Connect is operated by T3 Interactive LLC.
