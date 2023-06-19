# Servidor Windows (Instalação e Configurações)

![capa2](https://github.com/Sergin15/Windows-Server/assets/124715236/fe6e3c4d-5f0d-4887-bbdd-4a1f16652b06)


## Introdução

O Windows Server é um sistema operacional da Microsoft projetado para servidores e infraestruturas de rede. Ele oferece recursos avançados, como compartilhamento de arquivos, serviços de diretório, virtualização e gerenciamento centralizado. É amplamente utilizado em organizações de todos os tamanhos e é altamente compatível com aplicativos de terceiros. O Windows Server possui diferentes edições para atender às necessidades específicas das organizações. Em resumo, é uma solução confiável para hospedar serviços e aplicativos empresariais. Espero que este tutorial ajude você, bons estudos.

## Baixar a `.iso`

Acesse o [Site Oficial ](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) para fazer o download do arquivo `.iso` do Windows Server 2016. Usarei a versão em Inglês (Estados Unidos) de 64 bits.

![1](https://github.com/Sergin15/Windows-Server/assets/124715236/c46cc4ca-4a54-44fb-a212-203f01794d56)

Aguade o download ser concluído para prosseguir para a instalação.

## Nova Máquina Virtual

![2](https://github.com/Sergin15/Windows-Server/assets/124715236/425c5830-13fd-436f-8003-c44ee49d018d)

No virtualBox, clique em 'Novo' para cirar uma nova máquina virtual.

***

![3](https://github.com/Sergin15/Windows-Server/assets/124715236/c3adc914-9b89-4885-95ea-fd8aab7c74e0)

No passo seguinte, escolhe-se um nome para o servidor, a pasta onde a máquina virtual será armazenada e o arquivo `.iso` baixado anteriormente.

***

![4](https://github.com/Sergin15/Windows-Server/assets/124715236/0f5cca96-92cb-4437-bd54-54b89ca2faad)

Aqui são as informações de Hardware, no meu caso estou utilizando 3GB de memória e 2 núcleos de processamento, você pode escolher de acordo com as limitações da sua máquina.

***

![5](https://github.com/Sergin15/Windows-Server/assets/124715236/eea00244-9e4e-490d-bde6-50de3a2bae68)

Nesta etapa determina-se o tamanho do disco a ser destinado para a máquina virtual, mais uma vez, você pode escolher de acordo com as limitações da sua máquina, para o Windows Server 2016 é recomendável um tamanho mínimo de 30GB.

***

![6](https://github.com/Sergin15/Windows-Server/assets/124715236/4d07280a-164a-4ff3-82b7-8bcc998b8534)

Aqui são informações gerais da máquina a ser criada. Clique em 'Finalizar'.

***

![7](https://github.com/Sergin15/Windows-Server/assets/124715236/55ccb039-4e01-4e10-94a7-627bf03ff73f)

Antes de iniciar a instalação, é recomendável que se desligue a internet da VM para agilizar o processo. Para fazer isso, acesse as confirgurações da VM, na aba 'Rede' altere para 'Placa em modo brigde' e desmarque a caixinha de 'Cabo conectado', como na imagem acima.

***

![8](https://github.com/Sergin15/Windows-Server/assets/124715236/b0b5c1b2-39ca-48a4-95dc-63f4ddfc7c01)

Após as alterações, clique em 'Iniciar' para inciar a instalação.

***

![9](https://github.com/Sergin15/Windows-Server/assets/124715236/81d2f67f-867a-411d-a09b-79beb4c127b9)

Aguarde...

***

![10](https://github.com/Sergin15/Windows-Server/assets/124715236/74c15968-c0c7-4f9a-b69e-3e259e49a76b)

Aqui são informaçoes de Idioma, clique em 'Next'.

***

![11](https://github.com/Sergin15/Windows-Server/assets/124715236/9bca2f7e-b882-422b-b8a9-f6cf069e531c)

Clique no botão para iniciar a instalação.

***

![12](https://github.com/Sergin15/Windows-Server/assets/124715236/d2303893-a567-4fcb-a9f3-bef61c057007)

Nesta etapa, escolhe-se a versão a ser instalada, utilize a mesma marcada na imagem acima.

***

![13](https://github.com/Sergin15/Windows-Server/assets/124715236/56d4ffff-f5ef-4a85-bae0-998003192a64)

Aceite os termos para continuar.

***

![14](https://github.com/Sergin15/Windows-Server/assets/124715236/9f8e4702-7bbb-4bb7-9d13-02f8db213494)

Clique na segunda opção (Custom: Install Windows only (advanced).

***

![15](https://github.com/Sergin15/Windows-Server/assets/124715236/9a4ff78c-784b-40ba-93f6-e331251fa902)

Selecione o disco para a instalação.

***

![16](https://github.com/Sergin15/Windows-Server/assets/124715236/7b0973c5-5697-4bbd-be67-0233110ee011)

Aguarde...

***

![17](https://github.com/Sergin15/Windows-Server/assets/124715236/1ca390ac-df3d-4d66-9ba8-be9786fb2e81)

Escolha uma senha forte para o usuário Adminitrador.

***

![18](https://github.com/Sergin15/Windows-Server/assets/124715236/18c10c2a-1e64-425a-936a-52c5dba4c97b)

Esta é a tela de bloqueio padrão do Windows Server.

***

![19](https://github.com/Sergin15/Windows-Server/assets/124715236/31f07085-6874-4e8d-b5a6-952c15f7751a)

Como eu estou utilizando o Windows, ao clicar `Ctrl + Alt + Del` é a minha máquina real que responde a esse comando, por isso tive que utilizar o teclado virtual, como na imagem acima. Talvez você não tenha esse problema se estiver utilizando Linux, mas se tiver, basta fazer da mesma forma.

***

![20](https://github.com/Sergin15/Windows-Server/assets/124715236/cdd083d9-66ea-446a-b953-3dd774160ce5)

Entre com a senha escolhida dois passos atrás.

***

![21](https://github.com/Sergin15/Windows-Server/assets/124715236/bc8dd2d7-6690-450e-a474-072d15d73908)

Pronto, instalação concluída. Esta é a área de trabalho do Windows Server, a qual lembra bastante os Windows 8 e 10.




