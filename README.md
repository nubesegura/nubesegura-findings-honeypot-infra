# nubesegura-findings-honeypot-infra

Test repository. It has a CloudFormation template with insecure settings **on purpose**, to see real findings in the findings tracker.

- `templates/insecure.yaml` is only scanned. No workflow deploys it and there are no cloud credentials here. Never deploy it.
- `.github/workflows/infra-scan.yml` sends the result of `main` to the tracker, on each push and on Mondays.
- `.github/workflows/findings-check.yml` compares the findings with the exceptions of the tracker; it is run by hand, and a red run is expected until they are accepted.
- To see a finding solved, correct the setting and merge to `main`.
