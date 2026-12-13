# Testing

How changes are tested before they reach the production VM.

## The test VM

<!-- VM 101 (ubuntu-test): what it mirrors, how it differs (no Tailscale, its
own data disk), which switches it enables. -->

## Workflow for a change

<!-- Check mode with --diff, real run on ubuntu-test, rerun expecting changed=0,
then prod. -->

## Running one phase

<!-- --tags firewall|samba|docker|gitea|pihole, --limit. -->

## Known check-mode limits

<!-- Tasks skipped in check mode on a fresh host (new repositories, new Compose
files) and why. -->
