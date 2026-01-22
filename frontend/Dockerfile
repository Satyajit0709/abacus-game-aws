FROM httpd:2.4-alpine

# Copy HTML files with proper permissions
COPY --chmod=644 index.html /usr/local/apache2/htdocs/
COPY --chmod=644 admin.html /usr/local/apache2/htdocs/

# Copy Apache configuration
COPY httpd.conf /usr/local/apache2/conf/httpd.conf

EXPOSE 80

CMD ["httpd-foreground"]
