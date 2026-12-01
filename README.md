# HAR Privacy Check demo

This repository uses [HAR Privacy Check](https://github.com/TitanGra16/har-privacy-check)
to scan a synthetic HTTP Archive fixture in GitHub Actions.

The fixture represents a fictional profile endpoint. All example data is synthetic.

## Detection demo

The [first scan](https://github.com/TitanGra16/har-privacy-check-demo/actions/runs/46766874863/job/143069821741) flagged two synthetic sensitive fields in the response body. [Pull request #1](https://github.com/TitanGra16/har-privacy-check-demo/pull/1) shows the fixture and its cleanup.
