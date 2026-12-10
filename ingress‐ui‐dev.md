```
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    meta.helm.sh/release-name: ui
    meta.helm.sh/release-namespace: dev
    nginx.ingress.kubernetes.io/affinity: cookie
    nginx.ingress.kubernetes.io/backend-protocol: HTTP
    nginx.ingress.kubernetes.io/proxy-body-size: 1000m
  labels:
    app: ui
    app.kubernetes.io/instance: ui-dev
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: ui
  name: ui
  namespace: dev
spec:
  ingressClassName: nginx-base
  rules:
    - host: ui.eks.nonprod.example.com
      http:
        paths:
          - backend:
              service:
                name: ui
                port:
                  number: 80
            path: /
            pathType: ImplementationSpecific
```