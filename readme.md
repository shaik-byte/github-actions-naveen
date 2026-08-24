.github/actions/greetings/action.yml

name: Greetings Action


runs:
  using: composite

  steps:
    - name: Welcome
      run: echo "Hello from Composite Action"

    - name: Message
      run: echo "Learning GitHub Actions is easy"

    - name: Finish
      run: echo "Composite Action completed"




.github/workflows/main.yml


name: Composite Action Demo

on:
  workflow_dispatch:

jobs:
  demo:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        run: echo "cheking out the code"

      - name: Run Composite Action
        uses: ./.github/actions/greetings