```c#
if (forcePasswordChangeOnNextLogin)
                _shopperService.ForcePasswordChange(shopperId, forcePasswordChangeOnNextLogin);

            var passwordResetToken = _authProvider.GetResetToken(shopperId);

            if (!passwordResetToken.Valid)
                return false;

            var resetPasswordRequest = new ResetPasswordRequest
            {
                NewPassword = newPassword,
                ResetToken = passwordResetToken.ResponseObj.ResetToken
            };

            return _authProvider.ResetPassword(resetPasswordRequest).Valid;
```