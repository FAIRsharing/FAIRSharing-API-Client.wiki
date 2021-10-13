# Install:

## Requirements:
- npm >= 6.14
- node >= 14

## Step 1: register an account at https://fairsharing.netlify.app/#/accounts/signup
You can also do it using the library, but you will need to extract the token from the link you receive by email.

## Step 2: edit your account to add a new organisation.
Without this step you will not be able to interact with the client (error 401 or 403).
Go to https://fairsharing.netlify.app/#/profiles/edit and add an organisation to your profile from the bottom left table (or create a new one from the right table).

## Step 3: installing from source:
At the moment, the easiest way is to clone the repo at https://github.com/FAIRsharing/FAIRSharing-API-Client and 
install npm dependencies (the npm package will be published after the first test phase). You can then run:
```
npm pack
```
This generates a .tgz file.
Create a new project, copy the .tgz file inside it and add it to the package.json dependencies:
```json
{
  "dependencies": {
    "fairsharing-api-client": "./fairsharing-api-client-0.0.1-alpha.0.tgz"
  }
}
```

## Step 4: setup the client

### In node / webpack:
```js
// import the library and create the client.
const fairsharingClient = require("fairsharing-api-client")
let client = fairsharingClient("https://dev-api.fairsharing.org")

// When in the browser, you can enable a cache that relies on the localStorage. The input is in hours, default to 24.
// You will get a warning if trying to enable the cache in node.
client.enableCache(1)

// Login with a promise. Also works with async if needed.
client.login("user", "password").then(async () => {
    // You can now execute all query asynchronously
    let records = await client.searchRecords({q: "GenBank", page: 1, perPage: 5});
    console.log(records)
    await client.logout(); // Logout after you are done
}).catch((e)=> {
    console.log("ERROR:", e)
}).finally(() => {
    client.clearCache(); // clear the cache when you are done.
})
```

### In the browser:
```html
<!-- Import the transpiled code -->
<script type="application/javascript" src="./node_modules/fairsharing-api-client/dist/fairsharing.min.js">
</script>
<!-- Alternatively, you can use it directly from the CDN 
<script type="application/javascript" src="https://fairsharingapiclientcdn.netlify.app/fairsharing.min.js">
</script>
-->

<!-- Now, client is a function available through window.client() -->
<script type="module">
    let client = fairsharingClient("https://dev-api.fairsharing.org")
    // When in the browser you can enable a cache that relies on the localStorage
    // The input is a timer in hours, default to 24 if none is given
    client.enableCache(1)

    client.login("user", "password").then(async () => {
        // First request hits the servers
        let country = await client.getCountry(1);
        console.log(country)
        // Second request hits the cache
        country = await client.getCountry(1);
        console.log(country)
        // Logout and clear the cache when you are done
        await client.logout();
        client.clearCache();
    }).catch((e)=> {
        console.log("ERROR:", e)
    })
</script>
```

## Step 5: check the documentation: https://fairsharingapidoc.netlify.app/
For the list of methods you can use.

# Report:
Create a new issue and select the "Test Report" <a href="https://github.com/FAIRsharing/FAIRSharing-API-Client/issues/new?assignees=&labels=test+report&template=test-report.md&title=%7BUsername%7D+-+Test+report+%231">template</a>.