# Отчет по лабораторной работе №6. Балансирование нагрузки в облаке и авто-масштабирование

## Цель работы

Закрепить навыки работы с AWS EC2, Elastic Load Balancer, Auto Scaling и CloudWatch, создав отказоустойчивую и автоматически масштабируемую архитектуру.

## Выполнение работы

### Шаг 1. Создание VPC и подсетей

1. Создала VPC с требуемыми параметрами.
2. Создала 2 публичные подсети и 2 приватные подсети в разных зонах доступности (`us-east-1a` и `us-east-1b`):
   - CIDR-блоки: `10.0.1.0/24` и `10.0.2.0/24`
   ![img](/images/img_1.png)
3. Создала Internet Gateway и прикрепила его к VPC.
4. В Route Table прописала маршрут для публичных подсетей:
   - Destination: `0.0.0.0/0` → Target: Internet Gateway
   ![img](/images/img_2.png)

### Шаг 2. Создание и настройка виртуальной машины

1. Запустила виртуальную машину в созданной подсети со следующими параметрами:
   - AMI: `Amazon Linux 2`
   - Тип: `t3.micro`
   - В настройках сети выбрала созданную VPC и подсеть
   - Назначила публичный IP-адрес (Enable auto-assign public IP)
   - В настройках безопасности создала новую группу безопасности с правилами:
     - Входящие правила:
       - SSH (порт 22) — источник: мой IP
       - HTTP (порт 80) — источник: 0.0.0.0/0
     - Исходящие правила:
       - Все трафики — источник: 0.0.0.0/0
   - В `Advanced Details` -> `Detailed CloudWatch monitoring` выбрала `Enable`
   - В настройках `UserData` указала скрипт init.sh для установки и запуска nginx

2. Дождалась, пока `Status Checks` виртуальной машины стали зелёными (`3/3 checks passed`).
3. Убедилась, что веб-сервер работает, подключившись к публичному IP-адресу виртуальной машины через браузер.
   ![img](/images/img_3.png)
   ![img](/images/img_4.png)

### Шаг 3. Создание AMI

1. В EC2 выбрала `Instance` → `Actions` → `Image and templates` → `Create image`.
2. Назвала AMI: `project-web-server-ami`.
3. Дождалась появления AMI в разделе AMIs.

![img](/images/img_5.png)
![img](/images/img_6.png)

**Что такое image и чем он отличается от snapshot?**  
Image (AMI) — это полный образ виртуальной машины, включающий операционную систему, конфигурацию и установленное ПО. Snapshot — это снимок только диска (volume) в определённый момент времени. AMI использует snapshots как основу, но включает дополнительные метаданные для запуска инстансов.

**Варианты использования AMI:**  
- Быстрое развертывание идентичных серверов
- Создание резервных копий настроенных систем
- Масштабирование приложений через Auto Scaling
- Миграция между регионами

### Шаг 4. Создание Launch Template

1. В разделе EC2 выбрала `Launch Templates` → `Create launch template`.
2. Указала следующие параметры:
   - Название: `project-launch-template`
   - AMI: выбрала созданную ранее AMI (`My AMIs` -> `project-web-server-ami`)
   - Тип инстанса: `t3.micro`
   - Security groups: выбрала ту же группу безопасности, что и для виртуальной машины
   - В разделе `Advanced details` -> `Detailed CloudWatch monitoring` выбрала `Enable`
3. Нажала `Create launch template`.
   ![img](/images/img_7.pngs)

**Что такое Launch Template и зачем он нужен?**  
Launch Template — это шаблон конфигурации для запуска EC2 инстансов, содержащий все необходимые параметры (AMI, тип инстанса, security groups и т.д.). Он нужен для стандартизации и автоматизации создания инстансов.

**Чем он отличается от Launch Configuration?**  
Launch Template — более новая и гибкая версия, поддерживает версионирование, множественные типы инстансов, spot instances, и может использоваться как для Auto Scaling, так и для ручного запуска. Launch Configuration устарел и имеет ограниченный функционал.

### Шаг 5. Создание Target Group

1. В разделе EC2 выбрала `Target Groups` → `Create target group`.
2. Указала следующие параметры:
   - Название: `project-target-group`
   - Тип: `Instances`
   - Протокол: `HTTP`
   - Порт: `80`
   - VPC: выбрала созданную VPC
3. Нажала `Next` -> `Next`, затем `Create target group`.
   ![img](/images/img_8.png)

**Зачем необходим и какую роль выполняет Target Group?**  
Target Group объединяет целевые ресурсы (EC2 инстансы), на которые Load Balancer распределяет трафик. Он отслеживает health checks инстансов и направляет запросы только на здоровые targets.

### Шаг 6. Создание Application Load Balancer

1. В разделе EC2 выбрала `Load Balancers` → `Create Load Balancer` → `Application Load Balancer`.
2. Указала следующие параметры:
   - Название: `project-alb`
   - Scheme: `Internet-facing`
   - Subnets: выбрала созданные 2 публичные подсети
   - Security Groups: выбрала ту же группу безопасности, что и для виртуальной машины
   - Listener: протокол `HTTP`, порт `80`
   - Default action: выбрала созданную Target Group `project-target-group`
3. Нажала `Create load balancer`.
   ![img](/images/img_9.png)
4. Перешла в раздел `Resource map` и убедилась, что существуют связи между `Listeners`, `Rules` и `Target groups`.

![img](/images/img_10.png)

**В чем разница между Internet-facing и Internal?**  
Internet-facing — балансировщик доступен из интернета и имеет публичный IP. Internal — балансировщик доступен только внутри VPC и имеет приватный IP для внутренних приложений.

**Что такое Default action и какие есть типы Default action?**  
Default action определяет, что делать с запросом, если он не совпадает ни с одним правилом. Типы: forward (перенаправить в target group), redirect (перенаправить на другой URL), fixed-response (вернуть статический ответ).

### Шаг 7. Создание Auto Scaling Group

1. В разделе EC2 выбрала `Auto Scaling Groups` → `Create Auto Scaling group`.
2. Указала следующие параметры:
   - Название: `project-auto-scaling-group`
   - Launch template: выбрала созданный ранее Launch Template (`project-launch-template`)
3. В разделе `Choose instance launch options`:
   - В разделе `Network`: выбрала созданную VPC и две приватные подсети
   - Availability Zone distribution: выбрала `Balanced best effort`
4. В разделе `Integrate with other services` выбрала `Attach to an existing load balancer`, затем выбрала созданную Target Group (`project-target-group`).
5. В разделе `Configure group size and scaling` указала:
   - Минимальное количество инстансов: `2`
   - Максимальное количество инстансов: `4`
   - Желаемое количество инстансов: `2`
   - Указала `Target tracking scaling policy` и настроила масштабирование по CPU (Average CPU utilization — `50%` / `Instance warm-up period` — `60 seconds`)
   - В разделе `Additional settings` поставила галочку на `Enable group metrics collection within CloudWatch`
6. Перешла в раздел `Review` и нажала `Create Auto Scaling group`.
   ![img](/images/img_11.png)

**Почему для Auto Scaling Group выбираются приватные подсети?**  
Приватные подсети обеспечивают дополнительную безопасность — инстансы недоступны напрямую из интернета. Доступ к ним осуществляется только через Load Balancer, что снижает поверхность атаки.

**Зачем нужна настройка Availability Zone distribution?**  
Эта настройка распределяет инстансы равномерно по зонам доступности для обеспечения отказоустойчивости. При отказе одной зоны приложение продолжит работать в других зонах.

**Что такое Instance warm-up period и зачем он нужен?**  
Instance warm-up period — время, необходимое новому инстансу для полного запуска и готовности принимать трафик. В течение этого периода метрики инстанса не учитываются при принятии решений о масштабировании.

### Шаг 8. Тестирование Application Load Balancer

1. Перешла в раздел EC2 -> `Load Balancers`, выбрала созданный Load Balancer и скопировала его DNS-имя.
   `project-lab06-alb-1834040969.eu-central-1.elb.amazonaws.com`
2. Вставила DNS-имя в браузер и убедилась, что вижу страницу веб-сервера.
3. Обновила страницу несколько раз и посмотрела на IP-адреса в ответах.
   ![img](/images/img_12.png)
   ![img](/images/img_13.png)

**Какие IP-адреса вы видите и почему?**  
Видны приватные IP-адреса инстансов из приватных подсетей (10.0.x.x). Load Balancer распределяет запросы между разными инстансами, поэтому при обновлении страницы IP-адреса меняются — это демонстрирует работу балансировки нагрузки.

### Шаг 9. Тестирование Auto Scaling

1. Перешла в CloudWatch -> `Alarms`, увидела автоматически созданные оповещения для Auto Scaling Group.
2. Выбрала одно из оповещений (`TargetTracking-XX-AlarmHigh-...`), открыла и посмотрела на график CPU Utilization. График показывал низкую нагрузку (около 0-1%).
   ![img](/images/img_14.png)
3. Открыла 6-7 вкладок браузера со следующим адресом:
   ```
   http://project-lab06-alb-1834040969.eu-central-1.elb.amazonaws.com/load?seconds=60
   ```
   ![img](/images/img_15.png)
4. Вернулась в CloudWatch и посмотрела на график CPU Utilization. Через несколько минут увидела рост нагрузки.
5. Подождала 2-3 минуты, пока CloudWatch не зафиксировал высокую нагрузку и не создал `Alarm` (отображено красным цветом).
   ![img](/images/img_16.png)
6. Перешла в раздел `EC2` -> `Instances` и увидела увеличение количества запущенных инстансов.
   ![img](/images/img_17.png)

**Какую роль в этом процессе сыграл Auto Scaling?**  
Auto Scaling автоматически обнаружил повышенную нагрузку на CPU (выше 50%) и запустил дополнительные инстансы для распределения нагрузки. Это обеспечило масштабирование приложения без ручного вмешательства и поддержание производительности системы.

### Шаг 10. Завершение работы и очистка ресурсов

1. Остановила нагрузочный тест (закрыла вкладки браузера).
2. Перешла в раздел `EC2` -> `Load Balancers`, выбрала созданный Load Balancer и удалила его (`Delete`).
3. Перешла в раздел `EC2` -> `Target Groups`, выбрала созданную Target Group и удалила её (`Delete`).
4. Перешла в раздел `EC2` -> `Auto Scaling Groups`, выбрала созданную группу и удалила её (`Delete`).
5. Перешла в раздел `EC2` -> `Instances`, выбрала все запущенные инстансы и завершила их (`Terminate`).
6. Перешла в раздел `EC2` -> `AMIs`, выбрала созданную AMI и удалила её (`Deregister`), при удалении выбрала удаление связанных снимков (snapshots).
7. Перешла в раздел `EC2` -> `Launch Templates`, выбрала созданный Launch Template и удалила его (`Delete`).
8. Перешла в раздел `VPC` и удалила созданные VPC и подсети.

Все ресурсы успешно удалены.
