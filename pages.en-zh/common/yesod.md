# yesod

## English introduction

> Helper tool for Yesod, a Haskell-based web framework.
> All Yesod commands are invoked through the `stack` project manager.
> More information: <https://github.com/yesodweb/yesod>.

## 中文介绍

## Command examples

- EN (no matching Chinese example): Create a new scaffolded site, with SQLite as backend, in the `my-project` directory:

`stack new {{my-project}} {{yesod-sqlite}}`

- EN (no matching Chinese example): Install the Yesod CLI tool within a Yesod scaffolded site:

`stack build yesod-bin cabal-install --install-ghc`

- EN (no matching Chinese example): Start development server:

`stack exec -- yesod devel`

- EN (no matching Chinese example): Touch files with altered Template Haskell dependencies:

`stack exec -- yesod touch`

- EN (no matching Chinese example): Deploy application using Keter (Yesod's deployment manager):

`stack exec -- yesod keter`
