# awesome-dart-backend

Dart servers resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [pub.dev/packages/shelf](https://pub.dev/packages/shelf)
- [pub.dev/packages/shelf_router](https://pub.dev/packages/shelf_router)
- [dartfrog.vgv.dev](https://dartfrog.vgv.dev/)
- [serverpod.dev](https://serverpod.dev/)

## Practical comparison

Build a paginated endpoint with a test that calls its handler without opening a socket.

Compare composable middleware with generated service contracts.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
