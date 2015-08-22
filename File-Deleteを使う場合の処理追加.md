slack-rubyにはfiles.deleteが実装されていないため、以下のようにコマンドを追加する必要がある

file:/vendor/bundle/ruby/2.1.0/gems/slack-ruby-1.1.0/lib/slack/rpc/client.rb

    22行目： define_command(@conn, "files",    %w{info list upload delete})
