List a user's forks

```bash
curl -snd '{
  "query": "query { user(login: \"'$USERNAME'\") { repositories(first: 100, isFork: true) { nodes { name pushedAt url } } } }"
  }
  ' https://$GHE.$DOMAIN.com/api/graphql 
```