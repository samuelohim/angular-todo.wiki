## Problem encountered:
~12:30pm 28-Aug-2017<br>
<br>
Environment configuration does not contain "environmentSource" entry.<br>
A new environmentSource entry replaces the previous source entry inside environments.<br>
To migrate angular-cli.json follow the example below:
<br>

## Solution to resolve:
### Step 1:
Locate angular-cli.json

### Step 2:
Replace<br>
<code>
"environments": { "source": "environments/environment.ts", "dev": "environments/environment.ts", "prod": "environments/environment.prod.ts" }
</code>
<br>

with<br>
<br>
<code>
"environmentSource": "environments/environment.ts",
      "environments": {
                        "dev": "environments/environment.ts",
                        "prod": "environments/environment.prod.ts"
                      }
    }
</code>
### Step 3:
<code>npm serve</code>