# Contributing

Thanks for taking the time. Issues and pull requests are welcome on any public repository here.

## Detection rules

For [detection-rules](https://github.com/sahilnikam2410/detection-rules):

- Map every rule to a MITRE ATT&CK technique.
- New rules go in as **draft**. A rule moves to **validated** only with evidence that it fired in a controlled run.
- Describe the known false positives.
- CI must pass: Sigma lint with zero issues, and Wazuh rules loading cleanly in `wazuh-analysisd`.

## Everything else

1. Open an issue first for anything bigger than a typo, so we agree on the approach.
2. Keep pull requests focused: one change per PR.
3. Explain *why* in the description, not just what.

## Ethics

Offensive-security material here is for authorised testing and lab use only. Contributions that target systems without permission will be closed.
