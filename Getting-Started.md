1. Add Rails Observatory to your Gemfile

```ruby
gem 'rails_observatory'
```

2. Run RedisStack

```shell
$ docker run -d --name redis-stack -p 6379:6379 -p 8001:8001 redis/redis-stack:latest
```
Note, RedisStack includes an excellent UI for browsing through your redis instance if you're interested in that kind of thing.

3. Mount the engine

```ruby
#config/routes.rb
mount RailsObservatory::Engine => "/observatory"
```
Note: For a production setup, you'll want to run this separate from your application, so you can monitor it even if it goes down!

4. Visit the web UI

Open a browser window and visit http://localhost:3000/observatory.  You're set! 🥳 


## Dispatching Custom Metrics

Rails Observatory can also track custom metrics via manual ActiveSupport::Notification calls:

```ruby
ActiveSupport::Notification.instrument('mycode.myapp') do
  # your code
end

# => This is automatically captured and stored in traces & available in Rails Observatory
```

Or you can use the api to manually submit custom metrics:

```ruby
RailsObservatory.timing(...) # => This will be sent to Redis
RailsObservatory.record_occurrence(...) # => 
```

