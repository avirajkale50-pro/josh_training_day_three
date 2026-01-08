# josh_training_day_three
Assignment Solution for day three

**Question:**
In your browser DevTools Network tab, trigger a request to any website (e.g., your own site or google.com) and inspect:

1. URL
2. Method
3. Request headers
4. Response headers
5. Body (if any)

---

**Answer:**

**1. URL**
It makes a request to:

```
https://leetcode.com/graphql/
```

So we can say:
a. LeetCode uses a single GraphQL endpoint
b. All dynamic data goes through this URL

**2. Method**
Method type:

```
POST
```

So we can say:
a. This is not a static fetch
b. We are creating something like a session

**3. Request Headers**
It contains:

```
authority: leetcode.com  
method: POST  
path: /graphql/  
scheme: https  
Accept: */*  
Accept-Encoding: gzip, deflate, br, zstd  
Accept-Language: en-GB,en;q=0.9,en-US;q=0.8  
Content-Type: application/json  
...
```

From this we can say:
a. The browser is sending JSON data
b. The user is **authenticated** (or session-aware)

**4. Response Headers**
It contains:

```
Status Code: 200 OK  
Server: cloudflare  
CF-Cache-Status: DYNAMIC  
Content-Type: application/json  
Content-Encoding: br  
```

From this we can say:
a. The request is successful
b. The response is dynamic (not cached)
c. The data is JSON

**5. Body**
Returned as JSON:

```json
{
    "data": {
        "learningContextV2": {
            "name": "Problem List",
            "backLink": "/problemset/",
            "nextQuestion": {
                "difficulty": "MEDIUM",
                "title": "Add Two Numbers",
                "titleSlug": "add-two-numbers",
                "questionFrontendId": "2"
            },
            "previousQuestion": {
                "difficulty": "HARD",
                "title": "Number of Ways to Paint Sheets",
                "titleSlug": "number-of-ways-to-paint-sheets",
                "questionFrontendId": "3802"
            }
        }
    }
}
```

The data returned is in JSON format and provides information about problems on LeetCode.
