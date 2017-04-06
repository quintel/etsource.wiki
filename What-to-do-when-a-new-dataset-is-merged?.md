# Staging env

1. Import etsource on 'beta'
2. Run `bundle exec cap staging memcached:flush` for etmodel
3. `ssh ubuntu@beta.et-engine.com`
4. `bundle exec rake deploy:calculate_datasets` (if log states that `<dataset>.pack` does not exist