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


$ mix phoenix.gen.html Post posts title:string content:text 
$ mix ecto.migrate

