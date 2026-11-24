# narwhal

The site at https://dockerstud.io is served by GitHub Pages from the `gh-pages` branch, not from `main`. To change the site, edit `gh-pages`.

Pages is private: you sign in with GitHub and need read access to this repo. `gh-pages` must keep `CNAME` (contains `dockerstud.io`) or the custom domain is dropped. DNS is in `docker/infra-terraform`, `infra/aws/default/route53/dockerstud_io.tf`.
