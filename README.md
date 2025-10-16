# .github-workflows-hello-world.yml
name: Hello World Workflow

on:
  push:
    branches:
      - main  # немесе master, егер негізгі тармағың сол болса

jobs:
  say-hello:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Say Hello
        run: echo "Hello from Magzzhan"

      - name: Show system info
        run: uname -a
