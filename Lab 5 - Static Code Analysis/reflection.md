# Lab 5 Reflection

## What did Pylint, Bandit, and Flake8 each contribute?

Pylint highlighted maintainability and correctness concerns, Bandit focused attention on security-sensitive code, and Flake8 identified formatting and style violations. Using all three gave me different views of the same program instead of treating one clean report as a complete review.

## Which finding had the greatest practical impact?

The SSH host-key behavior was the most important security issue because trusting an unknown host could allow the client to connect to an impersonated gate server. I changed the client to load trusted system host keys and reject unknown hosts. I also constrained the fare-file path and quoted it before building the fixed remote command.

## Why are there two Bandit suppressions in the final report?

Bandit reports two checks as disabled. The `B406` suppression is on the `ContentHandler` base-class import; the XML parser itself is `defusedxml.sax`. The `B601` suppression is on the required SSH `exec_command` call, whose command is fixed and whose path argument is validated and shell-quoted. I documented the context at the source lines and in the README so the suppressions can be reviewed.

## What did the static-analysis results not prove?

The tools reported no remaining active findings under their configured checks, but that does not prove the program has no defects. Static analysis does not exercise a real SSH connection or every fare input. The daily-cap issue also required understanding the intended fare rule, not merely cleaning style warnings.

## What would I review next?

I would add or review focused automated tests for fare boundaries, concession and peak/off-peak combinations, daily-cap behavior, invalid XML, and rejected SSH paths. I would also keep the suppression comments narrow and revisit them if the parser or remote-command design changes.
