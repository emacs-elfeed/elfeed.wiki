# Handy helpers

* [unpackaged/elfeed-filter-hydra: Easily configure Elfeed filters with a Hydra](https://github.com/alphapapa/unpackaged.el#filter-hydra)

# Extract feed URL from website

From https://github.com/emacs-elfeed/elfeed/issues/249

I couldn't find a function to do this, so I came up with this. It uses the s, org-web-tools, and esxml packages. I don't know if it is something you'd want to include in Elfeed (the dependencies could be eliminated, of course...and I should have used Elfeed's XML library, haha), but in case you or users might find it useful, here it is:

~~~ elisp
(cl-defun ap/feed-for-url (url &key (prefer 'atom) (all nil))
    "Return feed URL for web page at URL.
PREFER may be `atom' (the default) or `rss'.  When ALL is
non-nil, all feed URLs of all types are returned; otherwise only
one feed URL of the preferred type is returned.  When called
interactively, insert the URL at point."
    ;; TODO: Add domain if URL is relative?
    (interactive (list (org-web-tools--get-first-url)))
    (cl-flet ((add-protocol (protocol url)
                            ;; A feed URL might elide the protocol, like "//domain/index.rss", so we add
                            ;; it if necessary.
                            (unless (s-starts-with? protocol url)
                              (setq url (concat protocol
                                                (if (s-starts-with? "//" url)
                                                    ":"
                                                  "://")
                                                url)))
                            url))
      (let* ((protocol (second (s-match (rx (group "http" (optional "s")) "://")
                                        url)))
             (preferred-type (format "application/%s+xml" (symbol-name prefer)))
             (html (org-web-tools--get-url url))
             (dom (with-temp-buffer
                    (insert html)
                    (libxml-parse-html-region (point-min) (point-max))))
             (potential-feeds (esxml-query-all "link[rel=alternate]" dom))
             (return (if all
                         ;; Return all URLs
                         (cl-loop for (tag attrs) in potential-feeds
                                  collect (add-protocol protocol (alist-get 'href attrs)))
                       ;; Return the first URL of preferred type
                       (cl-loop for (tag attrs) in potential-feeds
                                when (equal preferred-type (alist-get 'type attrs))
                                return (add-protocol protocol (alist-get 'href attrs))))))
        (if (called-interactively-p)
            (insert (if (listp return)
                        (s-join " " return)
                      return))
          return))))

;; Use like:
;; (ap/feed-for-url "http://soylentnews.org/")
;; (ap/feed-for-url "http://soylentnews.org/" :prefer 'rss)
;; (ap/feed-for-url "http://soylentnews.org/" :all t)
~~~

# Fetch new feeds

~~~elisp
(defun my/elfeed-fetch-new-feeds ()
  "Update all feeds with zero entries."
  (interactive)
  (when (= 0 (elfeed-queue-count-total))
    (let ((all-feeds (make-hash-table :test 'equal)))
      (dolist (feed (elfeed-feed-list))
	(setf (gethash feed all-feeds) t))
      (with-elfeed-db-visit (entry feed)
	(remhash (elfeed-feed-url feed) all-feeds))
      (maphash (lambda (url _value)
		 (when url
		   (elfeed-update-feed url t)))
	       all-feeds)
      (run-hooks 'elfeed-update-init-hooks)
      (elfeed-db-save))))
~~~

