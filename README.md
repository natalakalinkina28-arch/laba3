<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="style.css">
    <script src="index.js"></script>
</head>
<body>
    <h1>Запись на прием питомца</h1>
      <form id="vetForm" novalidate>
        <div class="form-group">
            <label for="ownerName">Имя владельца</label>
            <input type="text" id="ownerName" placeholder="Иван Иванов">
            <div class="error-text" id="ownerNameError"></div>
        </div>
        <div class="form-group">
            <label for="phonenumber">Номер телефона</label>
            <input type="tel" id="phonenumber" placeholder="+7(912)123-89-00">
            <div class="error-tel" id="phoneError"></div>
        </div>
        
         <div class="form-group">
            <label for="pettype">Тип питомца</label>
              <select id="petType">
                    <option value="">-- Выберите тип --</option>
                    <option value="dog">Собака</option>
                    <option value="cat">Кошка</option>
                    <option value="bird">Птица</option>
                    <option value="rodent">Грызун</option>
                    <option value="reptile">Рептилия</option>
                    <option value="other">Другое</option>
                </select>
            <div class="error-text" id="rettypeError"></div>
        </div>
         <div class="form-group">
            <label for="ownerpetName">Имя питомца</label>
            <input type="text" id="ownerpetName" placeholder="Пушинка">
            <div class="error-text" id="ownerpetNameError"></div>
        </div>
         <div class="form-group">
            <label for="petAge">Возраст</label>
            <input type="number" id="petAge" placeholder="1" min="0" max="100">
            <div class="error-text" id="petAgeError"></div>
        </div>
          <div class="form-group">
            <label for="diseasepet">Симптомы, болезнь</label>
            <textarea id="disease" placeholder="Опишите, что беспокоит питомца..."></textarea>
            <div class="error-text" id="desiasepetError"></div>
        </div>
        <button>Отправить</button>
      </form>
</body>
</html>
