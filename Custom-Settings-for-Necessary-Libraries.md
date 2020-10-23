# Please see this page when:

- You need a custom library to be installed in the environment
- Your unit test failed due to the lack of the library

# How to add custom settings for necessary libraries

## 1. Modify `.circleci/config.yml` 

Add your custom installation to `.circleci/config.yml`. 

```yaml
- run:
  name: Custom Settings
  command: |
    # ========== Custom Settings ==========
    # Please install the libraries if necessary.
    # For example: "sudo apt-get update && sudo apt-get install -y curl"
    #
    # ========== END ==========
```

The environment is based on Debian, so use `apt-get` to install the library.

## 2. Modify `Dockerfile`

Add your custom installation code to `Dockerfile`.

```Dockerfile
# ========== Custom Settings ==========
# Please install the libraries if necessary.

# ========== END ==========
```

Same as `.circleci/config.yml`, use `apt-get` to install the library.

