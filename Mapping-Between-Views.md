### Mapping Between Views

| **Module View**        | **C&C View**            |
|------------------------|-------------------------|
| Person                 |  account management     |
| patient                |  account management     |
| nurse                  |  account management     |
| doctor                 |  account management     |
| hotline op             |  triage management      |
| triage application     |  triage management      |
| N/A                    |       All others        |

| **Module View**        | **Allocation View**     |
|------------------------|-------------------------|
| Person                 |  <ul><li>account management</li><li>account database</li><li>authentication service</li></ul>     |
| patient                |  <ul><li>account management</li><li>account database</li></ul>     |
| nurse                  |  <ul><li>account management</li><li>account database</li></ul>     | 
| doctor                 |  <ul><li>account management</li><li>account database</li></ul>     |
| hotline op             |  <ul><li>account management</li><li>account database</li></ul>     |
| triage application     |  <ul><li>triage management</li><li>triage database</li><li>medical history</li><li>notification system</li></ul>    |
| symptom     |  <ul><li>triage management</li><li>triage database</li></ul>    |
| N/A                    |       All others        |

| **C&C View**           | **Allocation View**     |
|------------------------|------------------------|
|  notification system   |   notification system  |
|  triage management     |   triage management                      |
|  account management                      |    account management                     |
|  location status                      |   <ul><li>location server</li><li>notification system</li><li>medical history</li><li>medical history database</li></ul>                     |
|  medical history                      |                        |
|  triage database                      |  triage database                      |
|  account database                      |  account database                      |
|  authentication service                      |    authentication server                    |




[SAD Home Page](https://github.com/SENG-350-2024-fall/Team5/wiki/Team5-SAD)