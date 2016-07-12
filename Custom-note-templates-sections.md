By default, note templates will be pulled from the app's repository.  To override these settings, perform the following steps.

1. `mkdir -p ~/.evertils/templates`
2. `touch ~/.evertils/config.yml`, add contents from https://gist.github.com/aapis/eac728662ce4df44615da956b3c86442

I want to override **templates**:

1. `touch ~/.evertils/templates/monthly.enml`, add whatever you want.
2. `evertils generate monthly`, note that it will use the template you just created

I want to add **custom sections**:

1. `nano ~/.evertils/config.yml`, add a Weekly section (using standard YML syntax)
2. `evertils generate weekly`, note the new custom section at the bottom of this template.