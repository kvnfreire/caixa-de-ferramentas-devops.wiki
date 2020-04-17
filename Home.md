Os exemplos estão organizados por capítulos. Exceto indicação contrária ou ausência do Vagrantfile, eles podem ser executados com:

```bash
$ vagrant up
```

Para se conectar use:

```bash
$ vagrant ssh
```

A pasta compartilhada pode ser acessada navegando até o diretório `vagrant`:

```bash
cd /vagrant
```

Se quiser repetir apenas o provisionamento, use:

```bash
$ vagrant provision
```

Se quiser parar uma máquina virtual use:

```bash
vagrant halt
```

As máquinas virtuais podem ser destruídas com:

```bash
$ vagrant destroy
```

Se o exemplo criar mais de uma máquina, utilize o nome da máquina:

```bash
$ vagrant ssh web
$ vagrant ssh db
$ vagrant ssh node1
```

Exemplos mais avançados com AWS e DigitalOcean precisam de chaves de API. Consulte o livro.