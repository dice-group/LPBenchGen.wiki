Welcome to the LPBenchGen wiki!


## Getting Started

### Download

Go to https://github.com/dice-group/LPBenchGen/releases/latest and download the `lpbenchgen-X.Y-SNAPSHOT.jar` file.


### Execute

Use the downloaded jar and execute as follows using a config file and a Benchmark name.

```bash
java -jar lpbenchgen-X.Y-SNAPSHOT.jar --config config.yml --name YOUR_BENCHMARK_NAME
```

The execution will use the config file `config.yml` and executes the configuration and saves the ontology to `YOUR_BENCHMARK_NAME-ontology.ttl` and the problems as a JSON file
to `YOUR_BENCHMARK_NAME-lp.json`.

## Configuration
For a full explanation on how to configure LPBenchGen see [Configuration](https://github.com/dice-group/LPBenchGen/wiki/Configuration)

## How we generate concepts?
Have a look at [Concept Generation](https://github.com/dice-group/LPBenchGen/wiki/Concept-Generation)