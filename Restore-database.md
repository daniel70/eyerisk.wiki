Om een database van de Heroku site te restoren op een dev computer voer je de volgende stappen uit:
1. maak backup in heroku (bij resources -> postgres -> tab durability
2. download de backup file, dit is een binaire file
3. op dev pc $ dropdb eyerisk
4. $ createdb --owner=eyerisk eyerisk
5. $ pg_restore -h localhost -U eyerisk -d eyerisk --no-owner b009.eyerisk.bak