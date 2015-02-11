Welcome to the jira_rest_api wiki!


curl -c cookiesfile https://testcloud.atlassian.net/rest/auth/1/session -d '{"username":"testcloud", "password":"iabtidb76ib"}' -H 'Content-Type: application/json' -X POST && echo -e "\n-----------------\n" && curl -b cookiesfile https://testcloud.atlassian.net/rest/api/2/projectthis litte script should be able to bypass 