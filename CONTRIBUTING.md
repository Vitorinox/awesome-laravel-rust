# Contributing

Thank you for helping keep this list accurate. Anyone can suggest a crate, including its own author.

## What qualifies

A crate can be added when all of these are true:

- It depends on the `laravel-rust` crate.
- It is published on crates.io.
- It has a public source repository.
- It has an open source license, stated in the repository and on crates.io.

Internal crates of the framework itself (`laravel-rust-core` and similar) are not listed as separate entries. Placeholder releases that do not yet depend on `laravel-rust` can be added once they do.

## How to add a crate

Add one line to the section that fits best. Keep the section in alphabetical order by crate name, with no special placement for any entry.

Format:

```
- [crate-name](https://crates.io/crates/crate-name) - One factual line taken from the crate's own description. [Repository](https://github.com/owner/repo). By owner.
```

Rules for the line:

- Use plain wording that matches the crate's own description. Do not add claims, comparisons or ratings.
- No marketing language, superlatives, exclamation marks, emoji or em dashes.
- Use the owner of the crate's repository in the "By" part.
- Mail has two groups: crates that work with any mail server, and drivers for one provider.

If no section fits, add the crate to "Other" and say so in the pull request.

## Pull request template

Copy this text into the pull request description:

```
Crate: 
crates.io link: 
Repository: 
License: 
Section: 

- [ ] The crate depends on laravel-rust
- [ ] The repository is public and has a license
- [ ] The line is in alphabetical order inside its section
- [ ] The description follows the crate's own description
- [ ] I am the author or I have told the author about this listing
```

## Corrections and removals

To correct a description or remove an entry, open an issue or a pull request. Authors can ask for their crate to be removed at any time.
