# LINEA examples

Example product lines for [LINEA](https://github.com/lbdudc/linea): modules, metamodels and lines you can load into a running LINEA and generate products from.

| Example | What |
|---|---|
| [`calculator/`](calculator) | A calculator web app as a **modular** line: four modules (`basic-module`, `basic-operations-module`, `advanced-operations-module`, `capabilities-module`), each product picking the operations it needs |

## Run LINEA with the calculator

You need Docker with Compose, and this repository next to a clone of LINEA:

```bash
git clone https://github.com/lbdudc/linea
git clone https://github.com/lbdudc/linea-examples
```

Start LINEA with the calculator's modules in its registry (`docker-compose.linea.yml` mounts them into the server):

```bash
cd linea/deploy
cp .env.example .env     # change JWT_SIGN_KEY and LINEA_ADMIN_PASSWORD
EXAMPLES_DIR=$(cd ../../linea-examples && pwd) \
  docker compose -f docker-compose.yml -f ../../linea-examples/docker-compose.linea.yml up -d
```

Open http://localhost:9000, sign in as `admin`, and:

1. **Modules** lists the four calculator modules.
2. **Lines → Create SPL**, kind **Modular**, and add the modules.
3. Create a product, tick the operations (`divide` and `square_root` need `decimal`) and **Generate product**.

The full walkthrough is in the documentation: https://lbdudc.github.io/linea-web/get-started/examples/

## Layout

```
calculator/
  metamodels/   featuremodel and common (the ones LINEA ships, for reference)
  modules/      the four modules
  spls/         spl-calculator (simple) and project-calculator (project): reference lines
```

`spls/` are exports of lines made on a GitLab; their `spl.json` points at `gitlab:linea/metamodels/featuremodel`, so on another host create the
line from the modules instead.

## License

Apache-2.0, as LINEA.
