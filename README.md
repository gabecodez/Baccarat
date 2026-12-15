# Baccarat

A JavaFX implementation of Baccarat with card, shoe, hand, and wagering models.

## Run locally

Install a JDK, the JavaFX SDK, and GNU Make in a shell with Unix utilities. Set `JAVAFX_HOME` to the SDK directory, then run `make` followed by `make run`. Run `make doc` to generate Javadocs in `docs2/`.

## Development

`src/baccarat/BaccaratApp.java` is the JavaFX entry point. The hand, shoe, and wager models are in `src/baccarat/`. Smoke-test a round and its displayed outcome after changes.
