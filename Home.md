Notes for development

```
$ mix phoenix.new blog  # create project
$ mix ecto.create # db create

# run tests
$ mix test
$ mix test test/lol/foo.exs
$ mix test test/lol/foo.exs:34

$ iex -S mix # console

$ mix phoenix.server


# Generators
$ mix phoenix.gen.html Post posts title:string content:text 
$ mix phoenix.gen.html Admin.Post posts title:string content:text # With namespace

# Migrations
$ mix ecto.migrate
$ mix ecto.rollback

# Routes
$ mix phoenix.routes

# Fake data
file: mix.exs  `{:faker, "~> 0.5", only: [:test, :dev]}`
$ mix deps.get

# Seeds
mix run priv/repo/seeds.exs


# Delete all posts
$ Blog.Repo.delete_all(Post)



