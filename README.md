# Laboratorio Lens

Requisitos: clúster de prácticas, `kubectl` configurado y permisos para crear recursos en un namespace.

## Instalación

```bash
kubectl apply -f 99-laboratorio-completo.yaml
```

## Comprobación

```bash
kubectl get all -n lens-lab
kubectl get events -n lens-lab --sort-by=.metadata.creationTimestamp
```

## Limpieza

La eliminación borra exclusivamente el namespace de prácticas y sus recursos:

```bash
kubectl delete namespace lens-lab
```

Los fallos de `app-crashloop` y `app-pending` son intencionados. No aplicar en producción.
