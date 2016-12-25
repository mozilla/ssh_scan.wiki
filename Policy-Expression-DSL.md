## Checklist
- [x] single rule parser (eq, neq, gt, lt, gte, lte)
- [ ] boolean parser
- [ ] abstract away single rule parsing, implement `rules`
- [ ] complex rules, `rulesets`
- [ ] allow `rulesets` to specify policy file outside of current file
- [ ] allow multiple policy sets in one file (and `defaults` anchoring)

## Intro
Policy files, stored at `policy/*.yml` can be specified through the `-P` flag. If no policy file is specified, all the policy files will be checked to see whether scan results match the rules in the file. When such a file is encountered, it  is taken as the policy file. If no policy files match, the fallback policy file is `mozilla_modern.yml`.

## Specifying rules
```yaml
# rules have variables, which are simple rules
rules:
  a: 
    - ssh_lib_eq
    - openssh
  b:
    - ssh_version_gt
    - 1.99
  ...

# rulesets are evaluated, each ruleset is made up of simple rules
rulesets:
  mozilla_modern: "a && b"
  mozilla_intermediate: "a && (b || c)"
```

## Possible extensions
1. So far the policy file looks something like

    ```yaml
    rules:
      ...
    rulesets:
      ...
    name: A
    auth_methods:
      ...
    kex:
      ...
    encryption:
      ...
    (so on)
    ```

    However, we could alternatively have something like

    ```yaml
    rules:
      ...
    rulesets:
      ...
    defaults: &defaults # using as anchor
      name: A
      auth_methods:
        ...
      kex:
        ...
      encryption:
        ...
    ```

    and using YAML anchors, we can specify multiple policy specifications in less, even specifying which policy specification to run

    ```yaml
    rules:
      ...
    rulesets:
      openssh_2: "a && b"
      openssh_3: "b && (c || d)"
      ...

    defaults: &defaults
      auth_methods:
      - publickey
      kex:
      - algo1
      - algo2

    openssh_2:
      <<: *defaults
      encryption:
      - algo3  

    openssh_3:
      <<: *defaults
      encryption:
      - algo4
    ```

2. As [gerhard-tinned](/gerhard-tinned) mentioned in [#293](/mozilla/ssh_scan/issues/293), we could also have another layer of hierarchy for rules. A master policy file may look like

    ```yaml
    rulesets:
      subdirectory/file1.yml: "a && (b || c)"
    ```

    where path to another policy file can be specified in the label for the rules it should be matched against.

## YAML Links
* [learnxinyminutes.com](https://learnxinyminutes.com/docs/yaml/)