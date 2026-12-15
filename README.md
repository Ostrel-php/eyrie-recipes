# Eyrie Flex recipes

[Symfony Flex](https://symfony.com/doc/current/setup/flex.html) recipes of [Eyrie](https://github.com/Ostrel-php/Eyrie), compiled in the format Flex reads from custom recipe repositories.

Eyrie is under MPL-2.0, which the contributed recipes repository does not accept, hence this repository ([ADR 0013](https://github.com/Ostrel-php/Eyrie/blob/main/docs/adr/0013-integrations.md)).

## Usage

Declare the endpoint once in the `composer.json` of the application, before installing Eyrie:

```json
{
    "extra": {
        "symfony": {
            "endpoint": [
                "https://api.github.com/repos/Ostrel-php/eyrie-recipes/contents/index.json",
                "flex://defaults"
            ]
        }
    }
}
```

If the application already has an `endpoint` list, for [Ostrel](https://github.com/Ostrel-php/recipes) for example, add the first address to it.

```bash
composer require ostrel-php/eyrie
```

The recipe registers the bundle, creates `config/packages/eyrie.yaml` with every option, and shows in `.env` how to define `DATABASE_URL`. The [Symfony guide](https://ostrel-php.github.io/Eyrie/guides/symfony/) explains what comes next.

## Maintenance

Do not edit the files of this repository: the recipe sources live in the [`recipe/`](https://github.com/Ostrel-php/Eyrie/tree/main/recipe) directory of Eyrie. Compile them with `make recipe` and copy the content of `var/recipes/` here.
