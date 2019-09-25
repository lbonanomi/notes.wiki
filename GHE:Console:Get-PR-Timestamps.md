```ruby
Repo.all.each do |repo|
	nwo = repo.name_with_owner;
	Repo.nwo(nwo).pull_requests.map.each do |pr| 
		print nwo;
		print ",PR,";
		puts pr.created_at;
	end
end
```