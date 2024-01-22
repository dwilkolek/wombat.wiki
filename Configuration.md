# Setup profile to access SSM/Parameter store

When accessing SSM/Parameter store app will use `ssm_profile` and fallback to profile used to log in.
ssm_profile defaults to `db_name`. To override it you need to put it into config file like in example below.

...
  "ssm_role": {
    "dba": "dba", //optional, cause the same as default
    "dbc": "dbc-infra"
  }
}
```
