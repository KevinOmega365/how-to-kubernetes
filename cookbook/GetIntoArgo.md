# Get into Argo

## Steps

1. Get a token
1. Copy the Authentication string
1. Port-forward into Argo

## Get a token

``` PowerShell
$token = kubectl -n df-common create token dataflow-argo-server --duration=8h
```

## Copy the Authentication string

``` PowerShell
Set-Clipboard -Value "Bearer $token"
```

## Port-forward into Argo

``` PowerShell
kubectl -n df-common port-forward --address 127.0.0.1 svc/argo-workflows-server 2746:2746
```
