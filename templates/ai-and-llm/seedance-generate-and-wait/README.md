# Generate a Seedance video and wait for completion

Import [workflow.json](workflow.json) into a self-hosted n8n instance with the [Seedance community node](https://github.com/AceDataCloud/SeedanceN8N) installed. Assign an Ace Data Cloud credential to both Seedance nodes. Generation is metered. Check your balance and edit the sample prompt before selecting **Execute workflow**.

The manual trigger starts one generation. The workflow stores its task ID, checks the same task every 15 seconds, and either returns the completed result or reports a failure or timeout. If polling times out, keep the task ID and query the existing job before creating another. Review the video before publishing it anywhere.

This is the [upstream workflow export](https://github.com/AceDataCloud/SeedanceN8N/blob/25e26ae7fd2d415dc1ecc37809380f7699cfa6bb/examples/generate-and-wait.json) (MIT, copyright Ace Data Cloud). Keep the supplied [license](LICENSE) with the export. The [public node guide](https://docs.acedata.cloud/en/integrations/n8n-seedance) covers installation and the two Seedance operations. The [upstream CI](https://github.com/AceDataCloud/SeedanceN8N/actions/runs/47688507381) ran the workflow graph test and verified packaged node loading in n8n 2.43.7.
