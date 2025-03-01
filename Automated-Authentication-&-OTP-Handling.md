import requests

class OTPManager:
    API_KEY = "YOUR_OTP_SERVICE_API_KEY"

    @staticmethod
    def get_otp(phone_number):
        url = f"https://api.otpservice.com/generate?phone={phone_number}&apiKey={OTPManager.API_KEY}"
        response = requests.get(url)
        return response.json().get("otp", "")
