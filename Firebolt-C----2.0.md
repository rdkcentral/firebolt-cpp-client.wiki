# Firebolt C++ 2.0 Architecture

The Firebolt native application ecosystem currently relies on two independent repositories that collectively provide Firebolt API access to C++ applications:

1. Firebolt C++ Client
1. Firebolt C++ Transport
While this separation originally provided clear ownership boundaries between API consumption and transport functionality, the implementation has gradually evolved such that both repositories now contain overlapping responsibilities, resulting in tighter coupling, duplicated logic, and increased maintenance costs.

As adoption of Firebolt native applications expands across RDK platforms, a reassessment of repository boundaries and responsibilities is necessary to improve maintainability, enable architectural evolution, and reduce long-term operational overhead.

## Goals

The proposed architecture separates Firebolt responsibilities into three distinct layers: Model, Transport, and Client. Each layer has a well-defined ownership boundary, reducing coupling and enabling independent evolution of data contracts, runtime behavior, and communication infrastructure.

>The Model layer defines what data looks like, the Transport layer defines how messages move, and the Firebolt Client layer binds the two together by managing request correlation, callback dispatch, and runtime execution. This separation creates a transport-agnostic, scalable, and extensible Firebolt programming model while maintaining strong type safety and minimizing framework overhead.

## Design Principles

## Layered Architecture

## Firebolt Model Layer

## Firebolt Transport Layer

## Firebolt Client Layer

## Request Lifecycle

## Async API Design

### Future-Based APIs

### Callback-Based APIs

## Migration Strategy

## Expected Benefits