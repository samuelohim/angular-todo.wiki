## Problem encountered:
Environment configuration does not contain "environmentSource" entry.<br>
A new environmentSource entry replaces the previous source entry inside environments.<br>
To migrate angular-cli.json follow the example below:
<br>

## Solution to resolve:
### Step 1:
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
### Step 2: <code>npm serve</code>