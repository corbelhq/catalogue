<h1 align="center">
  <img src="images/corbel.svg" alt="" width="80"><br>
  Corbel catalogue
</h1>

<p align="center">
  <strong>What the store of a Corbel installation shows.</strong><br>
  Parts of a page and services, each made by its own author.
</p>

<p align="center">
  <a href="#what-is-here"><strong>What is here</strong></a> •
  <a href="#open-and-closed"><strong>Open and closed</strong></a> •
  <a href="#what-to-expect"><strong>What to expect</strong></a> •
  <a href="https://github.com/corbelhq/components"><strong>Components</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/listed-nothing_yet-orange" alt="Listed: nothing yet">
  <img src="https://img.shields.io/badge/publishing-not_open_yet-orange" alt="Publishing: not open yet">
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/store-dark.png">
    <img src="images/store-light.png" alt="The first page of the store, in Italian, with invented integrations: a search, the categories, and the most used ones, each with a picture, its icon and one line that says what it does">
  </picture>
</p>

<p align="center"><em>The design of the store, here in Italian. These integrations are invented: none exists.</em></p>

> **Nothing is listed yet, and publishing is not open yet.** The tool that signs and checks an integration is not public.

## What is here

`releases/` holds one file for each integration, signed by whoever publishes it. The file says what the integration is, who makes it, what
it is sent and what it reaches. The program itself is never here: the file names it by the digest of its content, so what is installed is what
was signed.

| It can be | What it is |
|---|---|
| A **part** | Files that add something to a page |
| A **service** | A program that works for one application, on the owner's machine or on its publisher's |

A name belongs to the key that published it first.

## Open and closed

| | Who has the code | What everyone sees |
|---|---|---|
| **open** | Anyone may read it, at the address the file gives | Everything |
| **closed** | Only its author | That it exists, who makes it, what it is sent and what it reaches |

An owner may install either, and take it away. A closed one may first ask them to accept its author's terms.

## What to expect

- **Nobody examines the code of what is published.** The store says what a program is sent and what it reaches, before it is installed.
- **Only the owner of an installation installs**, with their password.
- **A catalogue is only a folder of signed files.** Whoever serves it can hold back a newer one, and cannot change what is in it.

## Licence

Each integration has the licence its file names.
