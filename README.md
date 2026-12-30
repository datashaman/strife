# Strife

The early shell of a run-based game, built with [Phaser](https://phaser.io) and Vue.

## Status

The menus and scene flow are in place, but there is no gameplay yet. Scenes exist for starting, pausing, resuming and quitting a run, for success, failure and run statistics, and for game options. Most are still empty.

## Run it

Requires Node.js. The project uses Yarn 4 through Corepack.

```sh
corepack enable
export YARN_NODE_LINKER=node-modules
yarn install
yarn dev-nolog
```

The `YARN_NODE_LINKER` setting is needed because Vite fails with Yarn's default Plug'n'Play mode here.

`yarn build-nolog` makes a production build in `dist`. The plain `dev` and `build` scripts do the same but also report the Phaser version and project name to the template's authors.

## Where things are

- `src/game/scenes/`: the scenes, with the run screens in `run/`
- `src/game/containers/`: the menu and confirmation dialog
- `src/game/PhaserGame.vue`, `src/game/EventBus.ts`: the link between Vue and Phaser

Based on Phaser's [Vue TypeScript template](https://github.com/phaserjs/template-vue-ts).
