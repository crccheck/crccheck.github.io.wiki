Integration tests should clean up after themselves

Error logs and above should only be emitted for actual errors. If your application regularly puts out error logs and nothing is wrong, you're using logs wrong.