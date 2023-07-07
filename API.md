## resty.coraza
This meta module provides a version sanity check against linked libcoraza library.

**syntax**: *waf = coraza.create_waf()*

Try to load libcoraza shared libraries. This function return the waf instance if it's being
successfully loaded and error if any.

