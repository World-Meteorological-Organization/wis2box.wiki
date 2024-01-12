# wis2box Pub/Sub Internal Message Bus micro-specification

## Overview

To support wis2box event driven architecture (EDA), this document describes the topic structure and payload.

## Topics and payload

|topic   |payload   |
|---|---|
| `wis2box/notifications` | WIS2 Notification Message (WNM) |
| `wis2box/storage` | S3 notification JSON format (?) |
| `wis2box/dataset/publication` | WMO Core Metadata Profile 2 (WCMP2)|
| `wis2box/dataset/unpublication/{id}` | None/empty|
| `wis2box/data_mappings/refresh` | None/empty|
