### Explain WSGI
- WSGI is not a server or a python module or a framework or an API or any kind of software. It is just an standard interface between web servers and Python web application frameworks.By standardizing behavior and communication between web servers and Python web frameworks, WSGI makes it possible to write portable Python web code that can be deployed in any WSGI-compliant web server. WSGI is documented in PEP 3333.

![What is WSGI](https://image.slidesharecdn.com/secretsofawsgimaster-170806022036/95/secrets-of-a-wsgi-master-2-638.jpg?cb=1504852163)

![(Waitress, Nginx/uwsgi, Gunicorn) -> WSGI <- (Pyramid, Flask, Django)](https://ruslanspivak.com/lsbaws-part2/lsbaws_part2_wsgi_interop.png)

![WSGI Interface](https://ruslanspivak.com/lsbaws-part2/lsbaws_part2_wsgi_interface.png)

core\wsgi.py

```
def get_wsgi_application():
    """
    The public interface to Django's WSGI support. Return a WSGI callable.

    Avoids making django.core.handlers.WSGIHandler a public API, in case the
    internal WSGI implementation changes or moves in the future.
    """
    django.setup(set_prefix=False)
    return WSGIHandler()
```
handlers\wsgi.py

```
class WSGIHandler(base.BaseHandler):
    request_class = WSGIRequest

    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.load_middleware()

    def __call__(self, environ, start_response):
        set_script_prefix(get_script_name(environ))
        signals.request_started.send(sender=self.__class__, environ=environ)
        request = self.request_class(environ)
        response = self.get_response(request)

        response._handler_class = self.__class__

        status = '%d %s' % (response.status_code, response.reason_phrase)
        response_headers = [
            *response.items(),
            *(('Set-Cookie', c.output(header='')) for c in response.cookies.values()),
        ]
        start_response(status, response_headers)
        if getattr(response, 'file_to_stream', None) is not None and environ.get('wsgi.file_wrapper'):
            response = environ['wsgi.file_wrapper'](response.file_to_stream, response.block_size)
        return response
```
