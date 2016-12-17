# How to configure your Firebase deployment!

All Firebase deployment settings are located in the `firebase.json` file at the root of your project directory. Don't see one? Visit the [Readme](README.md) for installation details or run `firebase init` from the Command Line.

The initial config will look something like:

```json
{
  "hosting": {
    "public": "app",
    "ignore": [
      "firebase.json",
      "**/.*",
      "**/node_modules/**"
    ]
  }
}
```

This file configures which files are published upon deployment.