```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    meta.helm.sh/release-name: api
    meta.helm.sh/release-namespace: dev
    nginx.ingress.kubernetes.io/backend-protocol: HTTP
    nginx.ingress.kubernetes.io/proxy-body-size: 1000m
    nginx.ingress.kubernetes.io/proxy-buffer-size: 128k
    nginx.ingress.kubernetes.io/proxy-buffers-number: '8'
    nginx.ingress.kubernetes.io/proxy-busy-buffers-size: 256k
  labels:
    app: api
    app.kubernetes.io/instance: api-dev
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: api
  name: api
  namespace: dev
spec:
  ingressClassName: nginx-base
  rules:
    - host: api.eks.nonprod.example.com
      http:
        paths:
          - backend:
              service:
                name: api
                port:
                  number: 8000
            path: /
            pathType: ImplementationSpecific
```