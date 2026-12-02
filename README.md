## Register New Function
![put](docs/images/put.png)

## Delete Existing Function
![delete](docs/images/delete.png)

## Use Existing Function
![use](docs/images/use.png)

Invoker Jobs run `/app/invoke.py` with `NDN_SCRIPT_NAME` and `NDN_SCRIPT_SOURCE`.
`NDN_SCRIPT_ARGS` optionally supplies a JSON array of strings as `arg0`, `arg1`, etc.
With `NDN_RESULT_FORMAT=json`, stdout contains an `NDNC_RUN_RESULT` JSON record
with the script's captured `stdout` and return `result` (binary results use a
base64 object). Script failures emit an `error` record and exit with a nonzero status.
Without this setting, script output and binary result saving retain their existing behavior.
