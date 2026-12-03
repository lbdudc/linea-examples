# LINEA examples

Example product lines for [LINEA](https://github.com/lbdudc/linea): metamodels, modules and lines you can load into a running LINEA and generate products from.

| Example | What |
|---|---|
| [`calculator-examples/`](calculator-examples) | A calculator web app: the metamodels `common`, `basic` and `featuremodel`, four modules (`basic-module`, `basic-operations-module`, `capabilities-module`, `advanced-operations-module`), and a line of each kind (plain, project and modular), each with a product |

## Run LINEA with the calculator

You need Docker with Compose, and this repository next to a clone of LINEA:

```bash
git clone https://github.com/lbdudc/linea
git clone https://github.com/lbdudc/linea-examples
```

Start LINEA with the calculator in its registry (`docker-compose.linea.yml` mounts its modules and its example lines into the server):

```bash
cd linea/deploy
cp .env.example .env     # change JWT_SIGN_KEY and LINEA_ADMIN_PASSWORD
EXAMPLES_DIR=$(cd ../../linea-examples && pwd) \
  docker compose -f docker-compose.yml -f ../../linea-examples/docker-compose.linea.yml up -d
```

Open http://localhost:9000 and sign in as `admin`: **Modules** lists the four calculator modules, and **Lines** the three example lines (`spl-calculator`, `project-calculator` and `modular-calculator`) with their products, ready to generate.

On GitHub or GitLab, publish everything once with `scripts/publish-registry.mjs` of the LINEA server (see [`calculator-examples/README.md`](calculator-examples/README.md#publishing)).

The full walkthrough is in the documentation: https://lbdudc.github.io/linea-web/get-started/examples/

## Layout

```
calculator-examples/
  metamodels/   common, basic and featuremodel
  modules/      the four modules
  examples/     spl-calculator (plain), project-calculator (project) and modular-calculator (modular), each with products/<name>/
```

## License

Apache-2.0, as LINEA.
