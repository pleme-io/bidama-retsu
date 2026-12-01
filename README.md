# bidama-retsu

retsu (列): lists, made total — size/first/rest/is_empty

retsu (列): a blue bidama: lists, made total — size/first/rest/is_empty

## Use

In a project's Bluefile:

```
source("bidama-retsu", "github:pleme-io/bidama-retsu", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("retsu", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/retsu/retsu.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/retsu` with its history.
