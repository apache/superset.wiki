To manually run a Cypress end-to-end (e2e) test run on Apache Superset and do so in a way that records to the Cypress Dashboard, you can navigate to that test [here](https://github.com/apache/superset/actions/workflows/superset-e2e.yml), and run it via the menu seen below. Note that you MUST enter a branch and/or PR... it will fail if both fields are left blank:

![image](https://github.com/apache/superset/assets/812905/b6ba71b3-9e4a-4fd4-84b4-c0382699625d)

You can also run the test on any specific PR by adding your branch and PR number to the following command:

`gh workflow run superset-e2e.yml --ref YOUR_BRANCH_NAME_HERE --field use_dashboard="true" --field pr_id="YOUR_PR_NUMBER_HERE"`