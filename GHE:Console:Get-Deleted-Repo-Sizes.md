```ruby
d = 0 ; for id in 9..20000 do Archived::Repository.where(owner_id: id).each do |repo| d = d + repo.disk_usage; end; end; puts d
```