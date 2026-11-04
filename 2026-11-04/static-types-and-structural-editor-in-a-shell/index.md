---
layout: article
title: A universal approach to mocking
abstract: Defunctionalise your continuations and your tests can run any computation a step at a time.
---

Jump to the end and see the shell

## I don't love shells.

A shell is an unforgiving environments.
Almost all shell languages are dynamically typed, most libraries/programs use abreviations, documentation refers to single letter flags and package management is tricky.

This post isn't going to be a discussion on the pros and cons of static typing.
In short. I am the kind of developer who miss-spells variables and forgets which letter is which flag.
Therefore, I want a statically typed language in my shell and as much editor help as possible.

Here's a short example of listing my accounts on DNSimple in a typical shell.

```sh
curl -s -H "Authorization: Bearer $DNSIMPLE_TOKEN" \
  -H "Accept: application/json" \
  https://api.dnsimple.com/v2/accounts | jq '.data[].created_at'
```

None of this type checks until it runs.
`jq` introduces its own syntax for selection.
Forgetting `-s` (for silent) will cause parsing to fail debug content is passed to `jq`.

To be fair DNSimple do have their own CLI that would allow me to write `dnsimple list accounts`.
But I have to remember another flag `--json` to get structured output and will also need `jq` to get at just the `created_at` field.

## Eat Your Greens (EYG)

EYG is my language [built for human](https://crowdhailer.me/2026-06-08/a-programming-language-for-humans/) and with a [structural editor](https://crowdhailer.me/2025-01-02/the-evolution-of-a-structural-code-editor/).
Putting EYG in the shell addresses all my complaints with a shell.

## No syntax errors

A structured (or projectional) editor means that you do not type unstructured text into the editor.
Each key press is a transformation of the program structure.

The shell starts with an empty program.
I press `e` to assign a variable and type `dnsimple`.
Pressing `q` opens a file picker and I choose the library from my file system.
The program now looks like this.

[screenshot 40s]

At no point did we type `let`, `=`, `import` or any `"`.

## Sound type inference

As soon as the import resolves, its type is checked.
You can see this type in the info line of the previous screenshot.

Types are rechecked after every transformation, the EYG type inference is simple so this is fast enough for every transformation.
This means any errors are immediatly shown in the editor.
i.e. after assigning a variable but before importing the module the vacant node is shown as an error.
This is an obvious error, the type inference is sound and will show every type error in a potential program.

[screenshot 30s]

## No abbreviations

Making the type information available to a structural editor is what allows the shell to avoid abbreviations.

Continuing with our example we can quickly interact with the imported module.
Press `v` (insert *v*ariable) and the editor knows all variables in scope, `dnsimple` is the only variable so we immediatly select it.
Press `g` (*g*et field) and the type inference tells us all the potential fields we may select from.
Tab autocompletes fields so we don't need to type full names.

[screenshot 52s]

The type information also makes dealing with error cases much quicker.
Press `m` (insert match) and the editor knows all the possible tag varients.
Using this information it creates a branch for every varient automatically.

[screenshot 3m37s]

## Quick and dirty

A type system can help a user.
The user should be given extra work to make the type system happy.
A user can run a program in the EYG shell even with errors.

In the screenshot above the editor highlights all the errors that it knows about.
By running this program I am taking responsibility for the assumption that the network is up and the token is valid.

## inline packages

`@standard:1` uniquely defines a package. You can drop any trust on the package manager by pinning the dependency.
Or skip the package manager at all any rely on a dependency purely by it's content.

## Is this an IDE in a shell

Maybe, I think we can quibble over definitions here.
