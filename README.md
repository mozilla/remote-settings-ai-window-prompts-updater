# Remote Settings Ingestion Cronjob - `ai-window-prompts` Collection

This repo contains code to update the [ai-window-remote-settings-prompts](https://github.com/Firefox-AI/ai-window-remote-settings-prompts) collection in PROD Remote-Settings. It is intended to be run as a scheduled job (cronjob) and run hourly.

## Install as a package

```
$ pip install .
```

This exposes helper functions for use in other projects:

```python
from ai_window_prompts_updater import collect_prompts_and_params, get_item, sync_collection
```

And installs a CLI entrypoint:

```
$ ai-window-prompts-updater
```

## Run

With local Remote Settings server:

```
$ docker run --rm --detach \
    -p 8888:8888 \
    --env KINTO_INI=config/testing.ini \
    mozilla/remote-settings
```

Create the source collection:

```
$ curl -X PUT http://localhost:8888/v1/buckets/main-workspace/collections/ai-window-prompts
```

And run the script.

**Note:** Provided `$GIT_TOKEN` must have access to [Firefox-AI/ai-window-remote-settings-prompts](https://github.com/Firefox-AI/ai-window-remote-settings-prompts)

```
$ uv sync
$ SERVER="http://localhost:8888/v1" GIT_TOKEN=$GIT_TOKEN uv run script.py

Fetch server info...✅
⚠️ Anonymous
Fetch records from source of truth...✅
Fetch current destination records...✅
Batch #0: PUT /buckets/main-workspace/collections/product-integrity/records/release - 201
Batch #1: PUT /buckets/main-workspace/collections/product-integrity/records/beta - 201
Batch #2: PUT /buckets/main-workspace/collections/product-integrity/records/esr - 201
Apply changes...3 operations ✅
Request review...✅
```

Alternatively, run via the package module:

```
$ SERVER="http://localhost:8888/v1" GIT_TOKEN=$GIT_TOKEN uv run -m ai_window_prompts_updater
```

### On Remote Settings official servers

([List of environment servers](https://remote-settings.readthedocs.io/en/latest/getting-started.html#environments))

**As yourself**:

Login on the Admin UI and copy the Bearer header value (UI top right bar)

And use it to run the script

```
$ read -s BEARER
$ AUTHORIZATION=$BEARER SERVER="https://remote-settings.mozilla.org/v1" GIT_TOKEN=$GIT_TOKEN python script.py
```

**Using an account**:

```
$ read -s PASSWD
$ AUTHORIZATION=fxrelay-publisher:$PASSWD ENVIRONMENT=prod GIT_TOKEN=$GIT_TOKEN python script.py
```

### Deploy ###

If you need to update the updater, note that merely merging a change into the main branch will not automatically update the updater build. To update the main container, you need to cut a new release. To do this:

- click on "Releases" (look on the right side of the main screen)
- click on "Draft new release"
- click "Select tag", then "Create new tag". Enter your new tag name. We've been using v{major}.{minor}.{subversion} (although what these refer to is not well-defined)
- create a title for the release
- add some description of what your update does
- select (or rather leave the default selection) release label as "Latest"
- click Publish release

This should cause the containers to be rebuilt with your update. 

