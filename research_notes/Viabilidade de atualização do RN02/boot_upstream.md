# Boot, NAND, atualização A/B e estado upstream — RN02, 2026-10-05

## Podemos gravar e depois atualizar o RN02?

### Takeaway

Em princípio existe caminho técnico para instalação persistente e futuras atualizações, mas o projeto atual ainda não tem imagem persistente RN02, boot em hardware comprovado, NAND validada ou rotina de atualização A/B. A resposta operacional hoje é **não gravar**. Há autorização para pesquisa/download local; as regras do projeto continuam proibindo flash e escrita no roteador.

### Cited Findings

| Evidência | Estado confirmado | Consequência |
|---|---|---|
| [Plano local](../../PORT_PLAN.md) e [registro de agosto](../../docs/status/2026-08-12-rn02-initramfs.md) | Build de initramfs passou verificações locais; captura UART recebeu zero bytes; boot não comprovado | Compilar não demonstra que U-Boot aceita ou executa o FIT |
| [Patch RN02](../../patches/openwrt/0001-qualcommbe-ipq53xx-add-Xiaomi-BE6500-RN02-initramfs.patch) | `FILESYSTEMS :=` vazio; DTS só habilita serial, memória e clocks básicos; NAND ausente | O produto desse patch é teste em RAM, não arquivo de instalação |
| Inspeção do workspace em 05/10 | `upstream-openwrt/` ausente; busca por `.itb` não encontrou artefato no projeto | SHA/8.257.536 bytes de agosto são registro histórico, não binário disponível e revalidado hoje |
| [MTD stock](../../port-intel/intel/mtd.txt), [DT sanitizado](../../port-intel/device-tree.tar.gz) | 128 MiB NAND; rootfs em `0x01040000`, rootfs_1 em `0x03a40000`, ambos `0x02a00000` = 42 MiB | Não há banco inteiro livre de 128 MiB; qualquer layout deve caber no banco e preservar o outro |
| [UBI stock](../../port-intel/intel/ubinfo.txt) | UBI ativo contém volume `kernel` estático e `ubi_rootfs` dinâmico; outra UBI contém `cfg`; PEB 128 KiB, LEB 124 KiB, I/O mínimo 2048 bytes | Não se pode tratar o FIT como imagem NAND bruta ou aplicar receita de eMMC |
| [NVRAM sanitizada](../../port-intel/intel/nvram-safe.txt) | `bootcmd=bootmiwifi`, flag A/B `flag_boot_rootfs`, flag de sucesso, ambiente APPSBLENV | A/B existe, mas não prova fallback automático, semântica de sucesso ou transação de atualização segura |
| [Handler antigo](https://github.com/openwrt/openwrt/blob/9b2c9d215cc2becb94aa800f8f06bf8798ac68db/target/linux/qualcommbe/ipq53xx/base-files/lib/upgrade/platform.sh) | Aceita apenas Ubiquiti; default retorna erro de placa não suportada | RN02 era explicitamente rejeitado pelo sysupgrade na base histórica |
| [Árvore atual da PR](https://github.com/openwrt/openwrt/tree/79ed48e488dfd3e13e463340f61542e863ce8781/target/linux/qualcommbe/ipq53xx), [sysupgrade genérico](https://github.com/openwrt/openwrt/blob/79ed48e488dfd3e13e463340f61542e863ce8781/package/base-files/files/sbin/sysupgrade) | Handler `ipq53xx/base-files/lib/upgrade/platform.sh` saiu com a separação do device Ubiquiti; script genérico exige `platform_check_image` | Na PR atual isolada, atualização continua não implementada; ausência de handler não habilita upgrade |

### Inferences

- Viabilidade teórica não significa que atualizar via painel stock funcione. Precisamos entender cabeçalho, validação e assinatura exigidos pelo atualizador Xiaomi; nada nos dumps prova aceitação de imagem customizada.
- Boot por `bootmiwifi` e boot manual de FIT em RAM são caminhos diferentes. Precisamos demonstrar ambos separadamente para instalação persistente. Não concluir que secure boot esteja ligado ou desligado.
- A etapa futura mínima de instalação é imagem própria com layout e nomes de volumes compatíveis, no banco inativo, seguida de verificação completa e seleção de boot só depois. Não reutilizar procedimentos do U7 Pro XGS: usa eMMC e política de assinatura própria.
- Atualizações seguintes exigem decisão explícita: preservar stock indefinidamente em um banco limita o uso de A/B para atualizações OpenWrt. Alternar bancos automaticamente pode sobrescrever o último stock. Instalação inicial, atualização rotineira e recuperação são três fluxos diferentes.
- Handler RN02 deve validar identidade/modelo, formato, tamanho e checksum; escolher banco por evidência confiável; respeitar NAND bad blocks/ECC/UBI; preservar ART, bdata, bootloader, ambiente e demais partições; documentar confirmação de boot/rollback e comportamento em falta de energia. Só depois de testes se pode prometer update confiável.

### Gaps

- Versão/capacidades efetivas do U-Boot, aceitação do FIT, assinatura, endereços RAM seguros, UART funcional, recuperação e comportamento de `bootmiwifi`/flags não foram demonstrados.
- Não existe rotina RN02 factory/sysupgrade no código analisado. Não foi compilada nova imagem nem testada instalação nesta pesquisa.
- O banco inativo não foi inspecionado nesta sessão. A análise usa dumps sanitizados existentes, sem acessar roteador.

## O que mudou no OpenWrt desde agosto?

### Takeaway

A PR IPQ53xx está mais limpa e corrige um problema importante de clock PPE, porém continua aberta e não contém RN02. O main oficial permanece sem subtarget IPQ53xx. CI de IPQ53xx passou; uma falha em IPQ50xx impede descrever toda a PR como verde.

### Cited Findings

- Main consultado: [`7ca66ebf0c4c20541ed765bb74363e3f1aa2e913`](https://github.com/openwrt/openwrt/commit/7ca66ebf0c4c20541ed765bb74363e3f1aa2e913), timestamp 05/10/2026 20:16:54 UTC. [`qualcommbe/Makefile`](https://github.com/openwrt/openwrt/blob/7ca66ebf0c4c20541ed765bb74363e3f1aa2e913/target/linux/qualcommbe/Makefile) declara kernel 6.18 e somente `SUBTARGETS:=ipq95xx`. Busca na árvore integral não encontrou perfil RN02 nem nome QCA8386.
- [PR #23161](https://github.com/openwrt/openwrt/pull/23161) está aberta, não merged, head `79ed48e488dfd3e13e463340f61542e863ce8781`, com oito commits. Em agosto eram dez, head `9b2c9d215cc2becb94aa800f8f06bf8798ac68db`.
- [Correção de 30/08](https://github.com/openwrt/openwrt/pull/23161#issuecomment-5470900495): tabela de clock PPE própria permite 300 MHz; antes compartilhava tabela CE limitada a 200 MHz. Autor relata resolver `rx_fifo_overflow` e remove workaround XGMAC TX queue 0 store-and-forward.
- [Mudança de 14/09](https://github.com/openwrt/openwrt/pull/23161#issuecomment-5668423157): Ubiquiti separado na [PR #25185](https://github.com/openwrt/openwrt/pull/25185), ainda aberta, head `4daa3c165b5449dec86c2e9b134b62c5c5d6d86a`. Pinctrl sai do nó MDIO genérico para ser definido por placa.
- A [PR #24966](https://github.com/openwrt/openwrt/pull/24966), dependência citada em agosto, foi merged: empacota `ath12k_wifi7.ko` após divisão do driver no mac80211 7.2. Isso corrige carregamento de módulo; não é prova de Wi-Fi RN02.
- CI de 17/09 no head atual: [build IPQ53xx passou](https://github.com/openwrt/openwrt/actions/runs/35204036897/job/105145947447), [check packages passou](https://github.com/openwrt/openwrt/actions/runs/35204036897/job/105145947292), [patches passaram](https://github.com/openwrt/openwrt/actions/runs/35204036897/job/105146310567). [IPQ50xx falhou](https://github.com/openwrt/openwrt/actions/runs/35204036897/job/105145940883): log confirma prompt novo `Qualcomm TEE Support (QCOMTEE) [N/m/?] (NEW)` durante `syncconfig`. Isso não é falha de execução em RN02 nem teste dele.

Comparação dos commits históricos com os atuais, ambos baixados; conteúdo completo das diferenças em `/tmp/rn02-research-20261005-boot/old-new-patch-content.diff`:

| Tema | SHA antigo → atual (abreviado) | Diferença relevante |
|---|---|---|
| fitblk inline FIT | `305ad716` → `a2bc5c17` | `git patch-id --stable` idêntico; trabalho para rootfs inline/eMMC, não instalador NAND RN02 |
| ath12k board ID | `ca1e3ac6` → `feb712d7` | Propriedade DT mudou `board_id` → `qcom,ath12k-board-id`; refresh mac80211 7.2 e incremento release |
| símbolos kernel | `f6633072` → `c05291cc` | Atualizado/refrescado; não assumir patch idêntico |
| PWM/MDIO | `0b3e2e48` → `300374a6` | Remove pinctrl específico de placa do genérico |
| NSSCC | `a32fc9f9` → `a415e6f5` | Tabela PPE até 300 MHz |
| PPE | `f5573cfd` → `e2b7ed0e` | Remove workaround TX store-and-forward; renumeração/refresh |
| PCIe2 | `4a67417b` → `f67a1d4e` | Reordenado; resets/mux ajustados também nos nós PCIe0/1; refresh DTS |
| subtarget | `37b05a13` → `79ed48e4` | Atualiza configuração do subtarget; não inclui RN02 |
| Ubiquiti | `dfc067d6` → separado | Device e plataforma upgrade saem para #25185 |
| remove source-only | `9b2c9d21` → ausente | Não há commit correspondente na nova lista |

Fontes para a tabela: [commits históricos](https://github.com/openwrt/openwrt/compare/1a289c47a817ab2e202f25854e1893d21b6dd483...9b2c9d215cc2becb94aa800f8f06bf8798ac68db), [commits atuais](https://github.com/openwrt/openwrt/pull/23161/commits). Apenas fitblk teve identidade de patch confirmada; sete demais não devem ser descritos como simples rebase sem alterações.

### Inferences

- Faz sentido preparar posteriormente uma nova base initramfs em checkout isolado, reaplicando somente o patch RN02 e revendo o bloqueio de sysupgrade; não substituir silenciosamente a baseline validada de agosto.
- CI comprova compilação da plataforma para o head testado, não estabilidade dos periféricos deste RN02 nem compatibilidade automática com main de outubro.

### Gaps

- Não foi executado rebase/cherry-pick/build RN02 nesta pesquisa. Não há teste de compatibilidade do patch exportado contra head atual.
- Não foram confirmados todos os efeitos funcionais dos refreshes dos oito commits; para integração, revisar os patches completos preservados.

## NAND tem caminho upstream e o que foi puxado?

### Takeaway

Existe referência mainline concreta para QPIC SPI NAND IPQ5332, inclusive commit de março já incorporado ao Linux. Isso é **informação anterior a agosto localizada agora**, não novidade dos últimos dois meses. Ela não está automaticamente no Linux 6.18 usado pela base e precisa de adaptação/validação na placa.

### Cited Findings

- [Commit Linux `2a3cd909b8a4c7c4360413cf78e01ba2970fbba4`](https://github.com/torvalds/linux/commit/2a3cd909b8a4c7c4360413cf78e01ba2970fbba4), incorporado em 26/03/2026, adiciona nós QPIC BAM e SPI NAND IPQ5332. Fonte original Qualcomm revisada por mantenedores.
- [DTS Linux no snapshot `67f0943b394d920b6c142aad8c6af94340342ae7`](https://github.com/torvalds/linux/blob/67f0943b394d920b6c142aad8c6af94340342ae7/arch/arm64/boot/dts/qcom/ipq5332.dtsi) tem `spi@79b0000`, compatibles `qcom,ipq5332-snand`, `qcom,ipq9574-snand`, três canais DMA e nós desabilitados por padrão. [DTS v6.18](https://github.com/torvalds/linux/blob/v6.18/arch/arm64/boot/dts/qcom/ipq5332.dtsi) não contém esse nó. [Driver SPI v6.18](https://github.com/torvalds/linux/blob/v6.18/drivers/spi/spi-qpic-snand.c) reconhece o fallback `qcom,ipq9574-snand`.
- [DT stock sanitizado](../../port-intel/device-tree.tar.gz) usa `nand@79b0000` com `qcom,ipq5332-nand`, quatro canais DMA incluindo `sts`, clock `io_macro`, `nand-ecc-strength=4`, `nand-ecc-step-size=512`, `nand-bus-width=8`. O endereço igual indica referência relevante; bindings distintos exigem port real, não simples copiar/colar.
- [Base OpenWrt de outubro](https://github.com/openwrt/openwrt/tree/7ca66ebf0c4c20541ed765bb74363e3f1aa2e913/target/linux/generic/backport-6.18) já tem correção genérica QPIC `441-v7.4-spi-spi-qpic-snand-publish-the-ECC-context-to-snandc.patch`. Nenhum patch de nó QPIC IPQ5332 apareceu na árvore qualcommbe atual/PR examinada. Presença de suporte SPI NAND genérico não habilita armazenamento RN02.

Download efetivamente realizado em `/tmp/rn02-research-20261005-boot/` (pesquisa isolada, sem alterar baseline):

| Conteúdo | Inventário |
|---|---|
| Estado OpenWrt | `main.json`, `main-tree.json`, `main/target/linux/qualcommbe/...`, incluindo Makefile/imagem/handler IPQ95xx |
| PR atual | `pr23161.json`, `pr23161-comments.json`, `pr23161-commits.json`, `pr-tree.json`, `pr23161.diff`; oito patches completos nomeados por SHA |
| Fontes PR | `pr23161/target/linux/qualcommbe/patches-6.18/03*`, `ipq53xx/config-default`, `target.mk`, image Makefile e scripts base-files upgrade |
| Comparação antiga | `old-commits.json`, dez patches completos nomeados por SHA, `old-pr23161/...`, `old-new-patch-content.diff` |
| CI/dependências | `checks100.json`, `ci-failure-extract.txt`, metadados #24966/#25185 |
| Linux NAND | `linux-v6.18-ipq5332.dtsi`, `linux-v6.18-snand.c`, `linux-master.json`, `linux-master-ipq5332.dtsi`, `linux-ipq5332-history.json`, `linux-ipq5332-qpic.patch` |
| Integridade | 139 arquivos, 8.879.443 bytes antes do manifesto; `SHA256SUMS` registra hashes de todos eles |

### Inferences

Ordem mínima recomendada, respeitando [gates locais](../../PORT_PLAN.md):

1. Restaurar/reproduzir build initramfs em checkout isolado quando for executar implementação; baixar fontes já foi feito, não implica imagem pronta.
2. Resolver UART e coletar capacidades U-Boot somente quando autorizado; provar boot transitório em RAM com ambiente volátil e sem `saveenv`, seguido de retorno ao stock por power cycle.
3. Portar nó QPIC/driver mínimo, pinos/clocks/DMA e ECC/OOB compatíveis; expor todas partições somente leitura; comparar mapa MTD byte a byte. Manter UBI desanexado no gate de leitura.
4. Provar Ethernet de recuperação e estabilidade; completar Wi-Fi conforme objetivos de uso.
5. Só depois desenhar imagem persistente/handler RN02, escolha e verificação do banco inativo, rollback e política de confirmação de boot; autorização nova antes de qualquer gravação.

### Gaps

- Driver SPI e ECC stock ainda não foram comparados por leitura de dados NAND no hardware. Não há prova de interoperabilidade ECC/OOB/BBT nem de identificação correta do chip.
- Nada foi enviado ao roteador, nenhum ambiente/flag/partição foi modificado, nenhum toolchain foi baixado e nenhuma imagem foi compilada nesta etapa.
