# MigraLint End-User License Agreement (EULA)

**Effective Date:** Version 1.0.0  
**Plugin:** MigraLint (`com.hagalistudio.migralint`)  
**Vendor:** HagAli Studio (`https://aligah94.github.io`)

By installing, copying, or using the **MigraLint** software plugin ("Software"), you agree to the terms of this End-User License Agreement ("Agreement"). If you do not agree to these terms, do not install or use the Software.

## 1. License Grant (Free Edition — v1.0.0)

Subject to your compliance with this Agreement, HagAli Studio grants you a non-exclusive, non-transferable, revocable, worldwide license to install and use MigraLint v1.0.0 on compatible JetBrains IDEs for personal, educational, or commercial software development purposes at no charge.

Future releases may introduce optional paid feature tiers licensed through JetBrains Marketplace under separate commercial terms. Use of v1.0.0 remains governed by this Agreement.

## 2. Advisory Static Linter Only

MigraLint is an **advisory static analysis tool only**. It evaluates SQL migration files and schema files locally using deterministic syntactic heuristics without connecting to live databases, inspecting live table sizes, evaluating database server versions/configurations, or guaranteeing runtime behavior.

MigraLint does **not** guarantee:
- Production safety or absence of data loss;
- Zero-downtime schema migrations or absence of lock contention;
- Completeness of hazard detection across all SQL dialects, extensions, or ORM tools;
- Regulatory, audit, or database compliance.

You remain solely responsible for reviewing, testing, backing up, and validating every migration script and schema change before applying it to any database environment.

## 3. Disclaimer of Warranties ("AS IS")

THE SOFTWARE IS PROVIDED **"AS IS"** AND **"AS AVAILABLE"**, WITH ALL FAULTS AND WITHOUT WARRANTY OF ANY KIND, EXPRESS, IMPLIED, OR STATUTORY, INCLUDING BUT NOT LIMITED TO IMPLIED WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY, NON-INFRINGEMENT, OR UNINTERRUPTED OPERATION.

## 4. Limitation of Liability

TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, IN NO EVENT SHALL HAGALI STUDIO OR ITS CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, EXEMPLARY, OR PUNITIVE DAMAGES, INCLUDING WITHOUT LIMITATION DATA LOSS, DATABASE CORRUPTION, PRODUCTION DOWNTIME, LOST PROFITS, OR BUSINESS INTERRUPTION, ARISING OUT OF OR RELATING TO THE USE OR INABILITY TO USE THE SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

## 5. Offline Operation & Privacy

MigraLint v1.0.0 operates 100% locally inside your IDE with zero network egress and zero telemetry. See [PRIVACY.md](./PRIVACY.md) for full details.

## 6. Third-Party Trademarks & Non-Affiliation

All third-party product names, database names, and ORM names referenced in documentation (including Prisma, Drizzle, PostgreSQL, MySQL, SQLite, and JetBrains IDE product names) are the property of their respective owners and are used solely as nominative compatibility references. HagAli Studio and MigraLint are not affiliated with, endorsed by, or sponsored by any third-party vendor.

## 7. Restrictions

You may not misrepresent the origin of the Software, remove copyright or disclaimer notices, or redistribute modified binaries under the **MigraLint** name without prior written permission from HagAli Studio.

## 8. JetBrains Marketplace Notice

HagAli Studio is the sole licensor of MigraLint. JetBrains s.r.o. and its affiliates ("JetBrains") are **not a party** to this Agreement and are **not responsible or liable** to you or any third party in any way with respect to MigraLint, its functionality, maintenance, support, or compliance with this Agreement.

