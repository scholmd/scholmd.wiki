This page lists jekyll plugins that are helpful for scholarly markdown

## Existing Plugins

- Use Pandoc as the Markdown parser [dsanson/jekyll-pandoc-plugin](https://github.com/dsanson/jekyll-pandoc-plugin)

- MathJax (not really a plugin, just add the javascript to the header).  Alternatively, convert equations to images with [cboettig/codecogs.rb](https://github.com/cboettig/labnotebook/blob/master/_plugins/jekyll-labnotebook-plugins/codecogs.rb) (e.g., so they show up in rss feeds)

- display the modification date ([cboettig/git_modified](https://github.com/cboettig/labnotebook/blob/master/_plugins/jekyll-labnotebook-plugins/git_modified.rb)), 
- Github history [cboettig/github_history.rb](https://github.com/cboettig/labnotebook/blob/master/_plugins/jekyll-labnotebook-plugins/github_link.rb), or 
- SHA hash [cboettig/git_sha.rb](https://github.com/cboettig/labnotebook/blob/master/_plugins/jekyll-labnotebook-plugins/git_sha.rb) of a post (since timestamping and versioning is [important for scholarly work](http://carlboettiger.info/2013/05/03/notebook-features-hashes-providing-an-immutable-and-verifiable-research-record.html))

(These Git related plugins could use work to make them more general, and are perhaps not strictly #schmd issues...)

## Wish List

- Parse all links and generate a reference list.  (e.g. via [GreyCite](greycite.knowledgeblog.org) and [CrossRef](http://crosscite.org/cn/) APIs). Optionally using CSL formatting specified in user's `_config.yaml` for both the references and for rewriting inline references.  

- Generate javascript [popovers](twitter.github.io/bootstrap/javascript.html#popovers) with twitter bootstrap providing the citation information given the link.  