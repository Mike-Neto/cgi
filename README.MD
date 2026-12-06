# gci - git checkout interactive

inspired by https://github.com/cookpete/git-checkout-interactive/tree/master, a quick interactive cli select for locally checked out branches

## Usage Example

    gci

## Install

    cargo install git-checkout-interactive

## Release/Publish to crates.io

    cargo bump --git-tag && cargo check && git add . && git commit --amend && git push --all

## All checks

    cargo build && cargo test && cargo bench && cargo fmt --check && cargo doc && cargo clippy
