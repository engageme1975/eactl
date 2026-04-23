# eactl

Bootstrap CLI for Engage AI (private Chatwoot fork).

Fetches the real `eactl` from your private repo and execs it — always gets the latest version.

## Quick start

```bash
# Install
bash <(wget -qO- https://raw.githubusercontent.com/engageme1975/eactl/main/eactl) --install

# Upgrade
bash <(wget -qO- https://raw.githubusercontent.com/engageme1975/eactl/main/eactl) --upgrade
```

Will prompt for repo, branch, and GitHub token if not provided.

## With flags

```bash
bash <(wget -qO- https://raw.githubusercontent.com/engageme1975/eactl/main/eactl) \
  --repo engageme1975/engage-me-chat \
  --branch main \
  --token ghp_xxx \
  --upgrade
```

## Via environment variables

```bash
export EA_REPO=engageme1975/engage-me-chat
export GITHUB_TOKEN="$(cat /root/.github_token)"
bash <(wget -qO- https://raw.githubusercontent.com/engageme1975/eactl/main/eactl) --upgrade
```
