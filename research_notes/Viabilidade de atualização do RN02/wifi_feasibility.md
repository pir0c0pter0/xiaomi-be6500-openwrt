# Wi-Fi, memória e maturidade dos ports BE6500 — 2026-10-05

## Existe firmware RN02 novo e utilizável?

### Takeaway
Há anúncio específico do Xiaomi BE6500 e uma base de drivers muito mais completa, mas ainda não há um perfil RN02 nem release público verificável no repositório VIKING examinado. As imagens atuais chamadas BE6500 de JDCloud e GL.iNet são para placas diferentes.

### Cited Findings
- Em 02/10/2026, VIKING_YFY anunciou Xiaomi BE6500 com PPE e relatou aproximadamente 110 MB de memória disponível com Wi-Fi; o texto público ainda diz que o firmware não foi disponibilizado e o código OWRT não foi enviado. Links adicionais estão ocultos atrás de login/resposta; não acessados. Não há metodologia, configuração, duração de teste nem quantidade de clientes para o número de RAM. O autor chama o CPU de “5312”, a 1,1 GHz. Isso, por si, não identifica uma variante incompatível: um compatible de família IPQ5332 e um SKU comercial IPQ5312 podem coexistir. Não substituímos a DT observada. — [Anúncio original](https://www.right.com.cn/forum/thread-8491748-1-1.html).
- Snapshot examinado: `VIKINGYFY/immortalwrt`, branch `owrt`, SHA `debb526453d79ad5a605ab340500bba50fafd201`. `target/linux/qualcommbe/image/ipq53xx.mk` não define RN02/Xiaomi BE6500. Define GL.iNet GL-BE6500 com `gl.inet,gl-be6500`, imagem factory GL.iNet, geometria NAND própria e `kmod-dsa-rtl837x`; isso não é o QCA8386 RN02. — [Perfis fixados](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/target/linux/qualcommbe/image/ipq53xx.mk).
- A API `/repos/VIKINGYFY/immortalwrt/releases` retornou `[]` em 05/10. Essa ausência é somente naquele repositório; não prova inexistência de binários em todos os canais privados. — [API releases](https://api.github.com/repos/VIKINGYFY/immortalwrt/releases).
- `sx-ui2/immortalwrt-be6500-port` em `a4a59e41d660e053b786e75ddfdc88102abf59b0` tem documentação v78 de 03/10, explicitamente limitada a **JDCloud RE-CS-06 / ZhaoYun BE6500**. O autor relata MLO, USB e sysupgrade, mas o procedimento envolve bootloader/GPT dessa outra placa. Nenhuma imagem/script dele deve ser aplicado ao RN02. — [Release v78 fixada](https://github.com/sx-ui2/immortalwrt-be6500-port/blob/a4a59e41d660e053b786e75ddfdc88102abf59b0/releases/2026-10-03-opkg-access-list-v78/README.md).
- A árvore JDCloud usa QSDK 14 Linux 6.6.116, ImmortalWrt 24.10 e integração própria; o README contém histórico com etapas antigas ainda descritas como não validadas. A seção de estado atual e o histórico não devem ser fundidos numa falsa validação RN02. — [README fixado](https://github.com/sx-ui2/immortalwrt-be6500-port/blob/a4a59e41d660e053b786e75ddfdc88102abf59b0/README.md).

### Inferences
- O anúncio é evidência de viabilidade em desenvolvimento, não um pacote reproduzível de instalação/atualização para esta unidade.
- JDCloud é uma referência para falhas de memória, firmware e MLO da mesma família. Seus offsets ART, número de rádios, bootloader e armazenamento não são parâmetros RN02.

### Gaps
- Não foram disponibilizados no material público examinado DTS, configuração final, imagem, checksum ou log de boot RN02 do anúncio.
- Não há evidência de sysupgrade repetido, recuperação ou estabilidade sustentada do RN02 nesse port.

## O ath12k cobre nossos rádios? O que falta em firmware e BDF?

### Takeaway
Existe driver para a família PCI observada e para o rádio AHB IPQ5332. A identificação torna o port plausível, mas continua faltando validar a combinação RN02 de firmware, dados de placa, calibração por unidade, memória e MLO.

### Cited Findings
- O dump sanitizado identifica IPQ5332 interno em 2,4 GHz, **um** endpoint QCN9224 PCIe ativo `17cb:1109` em 5 GHz e um segundo nó externo desativado. O stock apresenta 160 MHz em 5 GHz e phy MLO; não há evidência de uma terceira banda 6 GHz ativa. — [Verdade local](../../port-intel/FINDINGS.md), [estado de interfaces](../../port-intel/intel/iw-dev-scrubbed.txt), [DT sanitizada](../../port-intel/device-tree.tar.gz).
- Linux examinado em SHA `67f0943b394d920b6c142aad8c6af94340342ae7`: `drivers/net/wireless/ath/ath12k/wifi7/pci.c` define `QCN9274_DEVICE_ID 0x1109` e escolhe HW1/HW2 após leitura da revisão; `wifi7/ahb.c` registra `qcom,ipq5332-wifi`. Logo “QCN9224 no stock” versus “QCN9274 no ath12k” não é motivo isolado para rejeitar o driver, nem prova completa da revisão/runtime. — [PCI](https://github.com/torvalds/linux/blob/67f0943b394d920b6c142aad8c6af94340342ae7/drivers/net/wireless/ath/ath12k/wifi7/pci.c), [AHB](https://github.com/torvalds/linux/blob/67f0943b394d920b6c142aad8c6af94340342ae7/drivers/net/wireless/ath/ath12k/wifi7/ahb.c).
- A base VIKING usa mac80211 backports **7.2-r4**, não apenas o ath12k do kernel 6.18. Isso aumenta a diferença em relação ao nosso baseline e impede atribuir a melhora só ao kernel. — [Makefile mac80211](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/Makefile).
- A base fornece firmware IPQ5332/QCN9274 de `VIKINGYFY/ath12k-firmware-ddwrt` fixado em `bfa20b54c49903eb656d14880a98661655017684`; IPQ usa `q6_fw*.mdt`/segmentos e QCN9274 HW2 usa `firmware-2.bin`/`board-2.bin`. — [Pacote](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/firmware/ath12k-firmware/Makefile), [árvore firmware](https://github.com/VIKINGYFY/ath12k-firmware-ddwrt/tree/bfa20b54c49903eb656d14880a98661655017684).
- **Comparação binária concreta:** o `IPQ5332/hw1.0/bdwlan.b12` desse firmware e nosso `ipq5332_bdwlan.b12` têm 63.488 bytes, mas hashes diferentes: externo `7ee171ff36e42a7a8a40dec61577788dd9a98b967d0a25403404efb22e35d3fb`; RN02 `5c1561df04f212e8224072c7fada7b622a810fee825efa73a8344e9394b02691`. Mesmo nome e board-ID não garantem dados da placa correta. Esses são BDF genéricos, não dados individuais. — [BDF externo fixado](https://github.com/VIKINGYFY/ath12k-firmware-ddwrt/blob/bfa20b54c49903eb656d14880a98661655017684/IPQ5332/hw1.0/bdwlan.b12), [BDF RN02](../../port-intel/wifi-board-data/ipq5332_bdwlan.b12).
- A DT stock usa board-ID interno `0x12`, externo ativo `0x02`; os BDF locais correspondentes são `ipq5332_bdwlan.b12` e `qcn9224_bdwlan.b0002`. ART/bdata individuais não estão incluídos no material público. BDF de modelo, firmware executável e calibração da unidade são componentes diferentes. — [DT sanitizada](../../port-intel/device-tree.tar.gz), [inventário/limites do dump](../../port-intel/FINDINGS.md).
- O patch Qualcomm de julho atualiza BDF IPQ5332 de offset `0xC00000` para `0x1A00000` porque novas configurações Q6 compartilhadas podem sobrepor firmware; declara teste com `WLAN.WBE.1.6-01275`. O Linux fixado já contém `0x1A00000`. Isso mostra que reutilizar endereços stock com firmware diferente requer auditoria de mapa. — [Patch primário](https://lore.kernel.org/linux-wireless/20260710053534.879233-1-aaradhana.sahu@oss.qualcomm.com/), [cópia VIKING](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/106-wifi-ath12k-update-IPQ5332-BDF-address-offset.patch), [hw.c Linux](https://github.com/torvalds/linux/blob/67f0943b394d920b6c142aad8c6af94340342ae7/drivers/net/wireless/ath/ath12k/wifi7/hw.c).

### Inferences
- Precisamos validar um conjunto fechado driver+firmware+BDF+caldata+DT; atualizar só `firmware-2.bin` ou instalar `kmod-ath12k` não equivale a completar o port.
- Empacotar BDF RN02 em `board-2.bin` pode ser necessário, mas o índice correto deve vir do pedido real do ath12k/QMI e identificação da placa. Renomear arquivos ou copiar o pacote GL.iNet não prova isso.
- O fato de o stock operar MLO não demonstra MLO ath12k: são driver, firmware e interfaces de controle distintos.

### Gaps
- Ainda faltam logs RN02 ath12k de revisão HW, QMI board/chip ID, firmware carregado, aceitação BDF/calibração, inicialização AHB/PCI e associação dos clientes.
- Não foi demonstrado o formato/offset de calibração individual RN02 necessário ao novo driver. O offset de ART da JDCloud não pode ser transplantado.

## Os 512 MiB bastam para uso diário, MLO e atualizações?

### Takeaway
Há memória suficiente em tese para tentar uma configuração enxuta, mas nenhuma medição local OpenWrt comprova margem ou estabilidade. Memória reservada, perfil de firmware e limites de clientes precisam ser validados antes de prometer uso diário.

### Cited Findings
- A DT stock tem **104,5 MiB na união dos intervalos fixos ativos** de `reserved-memory`: WCNSS 35; TZ 2; rsvd1 0,5; caldb 5; MLO 17; Q6 ETR 1; U-Boot 4; SBL 1; PCI ativo 37; SMEM 1; m3 1 MiB. Não há sobreposição entre esses intervalos. O pool DMA ativo solicita outros 9 MiB dinamicamente, sem endereço fixo ali. O bloco PCIe0 de 37 MiB está `disabled` e não entra na soma ativa. `tzapp` não informa `reg` no dump. Cálculo por leitura dos nós da DT, sem acesso ao equipamento. — [DT fonte](../../port-intel/device-tree.tar.gz).
- Essa soma não é `MemAvailable`: exclui kernel, userspace, alocações posteriores Wi-Fi/EDMA, buffers, páginas/cache e reservas eventualmente fixadas pelo bootloader. O anúncio de 110 MB permanece somente relato do autor, sem reproduzibilidade. — [DT fonte](../../port-intel/device-tree.tar.gz), [anúncio](https://www.right.com.cn/forum/thread-8491748-1-1.html).
- VIKING patch 313 permite `qcom,ath12k-fw-memory-mode` no DTS; a justificativa é que selecionar perfil apenas pela RAM total não descreve duas famílias de rádio compartilhando recursos. Stock usa `tgt-mem-mode = 1`; as propriedades/bindings são diferentes, logo o valor deve ser traduzido com a enumeração e firmware corretos. — [Patch 313](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/313-ath12k-allow-dt-memory-mode-override.patch), [DT stock](../../port-intel/device-tree.tar.gz).
- Patch 317 reserva host DDR PCI e memória global MLO com nomes próprios, para evitar falha em grandes alocações contíguas e layouts diferentes entre PCI e AHB. Patch 320 trata solicitação AFC mesmo em hardware sem rádio 6 GHz, que de outra forma pode gerar erro de endereço NoC. São mecanismos relevantes, não prova de RN02 funcionando. — [Patch 317](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/317-ath12k-use-reserved-pci-host-ddr.patch), [Patch 320](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/320-ath12k-allocate-AFC-memory-from-fixed-PCI-host-DDR.patch).
- O fork contém correções de limite de peers MLO, recuperação independente UserPD e escolha do rádio discreto como primário. A presença de suporte e de correções específicas elimina a tese “ath12k não tem MLO”, mas exige testes da combinação concreta. — [Limite peers 322](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/322-ath12k-honor-firmware-ml-peer-id-limit.patch), [UserPD 331](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/331-ath12k-harden-independent-UserPD-reload.patch), [Primário MLO 337](https://github.com/VIKINGYFY/immortalwrt/blob/debb526453d79ad5a605ab340500bba50fafd201/package/kernel/mac80211/patches/ath12k/337-wifi-ath12k-prefer-discrete-radio-as-MLO-primary.patch).
- O nosso plano mantém primeiro boot serial/initramfs não comprovado, rádio desativado e imagem persistente ausente; atualizar essa base não fecha os gates de hardware automaticamente. — [Plano local](../../PORT_PLAN.md).

### Inferences
- Sequência de validação recomendada: primeiro initramfs/recovery; Ethernet; 2,4 GHz sozinho; 5 GHz sozinho; ambos sem MLO; MLO por último. Medir pressão de memória, alocação DMA, falhas firmware/Q6 e associação/reassociação/reload em cada etapa.
- Para uso diário, passar associação simples é insuficiente: tráfego sustentado, clientes simultâneos, WPA2/WPA3, DFS quando aplicável, reinicialização/reload e recuperação de crash precisam de evidência RN02. Não existe duração universal que garanta estabilidade.
- Para futuras atualizações, fixar o conjunto firmware/driver/DTS e repetir testes de regressão, pois mudanças no firmware podem alterar mapa de memória, BDF e QMI. Kernel modules devem corresponder exatamente ao kernel/ABI da imagem.
- Uma configuração enxuta pode ser viável com a margem relatada; serviços adicionais pesados e grande número de clientes reduzem essa margem. Os 110 MB não sustentam promessa de VPN/containers/serviços extras.

### Gaps
- Faltam medições locais OpenWrt de `MemAvailable`, memória contígua e picos com ambos rádios, clientes e MLO.
- Faltam limites seguros de clientes/SSIDs/RX rings para a placa e firmware escolhidos.
- Falta comprovação do ciclo instalar/atualizar/reverter sem perda do stock; Wi-Fi funcional isoladamente não resolve esse gate.
